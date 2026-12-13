# Cloud iOS build procedure (GitHub Actions, no Mac)

Reusable steps proven by this probe on 2026-12-13. They apply to any iOS app
that embeds the Keyman Engine, and most of them to any iOS app.

## 1. Runner and Xcode

- `runs-on: macos-26` (Apple silicon). Several Xcode 26.x versions are
  installed side by side; pick one explicitly:
  `sudo xcode-select -s /Applications/Xcode_26.6.app`.
- Apple requires Xcode 26 / iOS 26 SDK for App Store uploads (since
  2026-04-28) and a deployment target of iOS 13 or later (since 2026-09-09).
- Record `sw_vers`, `xcodebuild -version`, the SDK and Swift versions in every
  run; it makes later failures diagnosable.
- Costs: free in public repositories; in private repositories $0.062 per
  minute after the free plan's $12 monthly allowance (about 190 minutes).

## 2. Keyman Engine for iOS

- Download from `downloads.keyman.com/ios/stable/<version>/keyman-engine-ios-<version>.zip`.
  Keyman publishes the MD5 in `<file>.download_info`; verify it, and pin a
  SHA-256 you recorded yourself.
- The zip holds `KeymanEngine.xcframework` (device + simulator) and the
  samples, **not** its four dependencies.
- Dependencies: take `ios/Cartfile` and `ios/Cartfile.resolved` from the
  Keyman source at the release tag (`release@<version>`). The tag is
  annotated: pin the **commit** it points to
  (`gh api repos/keymanapp/keyman/git/tags/<tag-object-sha> --jq .object.sha`),
  not the tag object's SHA.
- Build them as Keyman does:
  `carthage checkout && carthage build --use-xcframeworks --no-use-binaries --platform iOS`
  (`brew install carthage` if absent). About 8-10 minutes; worth caching
  with `actions/cache`, keyed on `Cartfile.resolved` and the Xcode version.
- 18.0.255 pins Reachability 5.2.4, DeviceKit 5.7.0, sentry-cocoa 8.58.0,
  ZIPFoundation 0.9.20.

## 3. Building

- Device, unsigned (compile check):
  `xcodebuild -project X.xcodeproj -target X -configuration Release -sdk iphoneos CODE_SIGNING_ALLOWED=NO CODE_SIGNING_REQUIRED=NO CODE_SIGN_IDENTITY=""`
- Simulator: **sign ad hoc**; do not disable signing. Apple-silicon simulators
  kill apps whose embedded frameworks have invalid signatures
  (`SIGKILL (Code Signature Invalid)` in `dyld_sim`):
  `xcodebuild ... -sdk iphonesimulator CODE_SIGN_IDENTITY=- CODE_SIGNING_REQUIRED=NO`
- Under `set -o pipefail`, filter logs with `{ grep ... || true; }` so a
  filter that matches nothing does not fail the step.

## 4. Simulator smoke test

Make the test fail honestly: no `continue-on-error`; check signatures, crash
reports, loader errors and whether the app is still running, and `exit 1` on
any failure, while artifacts still upload with `if: always()`.

- Verify signatures before launching:
  `codesign --verify --deep --strict --verbose=2 <App>.app`.
- Do **not** launch with `simctl launch --console-pty` from a background
  shell in CI: the app is tied to the `simctl` process and is likely to end
  when it does (observed 2026-12-13: app ran for about 1.6 s, then disappeared
  without a crash report). Use a plain `xcrun simctl launch <udid> <bundle-id>`
  and read the logs instead.
- Is it still running? `xcrun simctl spawn <udid> launchctl list | grep UIKitApplication:<bundle-id>`
  shows a numeric PID while the app runs.
- Logs: include system processes to see termination reasons, e.g.
  `log show --predicate 'process == "<App>" OR process == "SpringBoard" OR process == "runningboardd"'`.
- Pick a simulator: `xcrun simctl list devices available -j | jq ...`;
  `xcrun simctl boot` then `xcrun simctl bootstatus <udid> -b` (boot takes
  about 3 minutes on a fresh runner).
- `xcrun simctl install`, then launch.
- Take screenshots at about 5 s and 30 s: an app that is
  still in the foreground at 30 s did not crash on launch.
- Collect `~/Library/Logs/DiagnosticReports/*<App>*.ips`; these crash reports
  are JSON (one header line, then the body) and decode with a short script.

## 5. Artifacts

Upload logs, `products.txt` (embedded frameworks, `Info.plist` keys,
`otool -L`), crash reports and screenshots with `actions/upload-artifact`.
Do not upload binaries unless needed.

## 6. Not yet covered

Signing with a distribution certificate and provisioning profiles stored as
encrypted secrets, archive/export of an `.ipa`, and upload to TestFlight with
an App Store Connect API key. These belong to the next phase.
