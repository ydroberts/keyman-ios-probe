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

- Pick a simulator: `xcrun simctl list devices available -j | jq ...`;
  `xcrun simctl boot` then `xcrun simctl bootstatus <udid> -b` (boot takes
  about 3 minutes on a fresh runner).
- `xcrun simctl install`, then launch with `--console-pty` in the background
  to capture stdout/stderr.
- Take screenshots at a few seconds and at about 25 seconds: an app that is
  still in the foreground at 25 s did not crash on launch.
- Collect `~/Library/Logs/DiagnosticReports/*<App>*.ips`; these crash reports
  are JSON (one header line, then the body) and decode with a short script.
- Mark the step `continue-on-error` so the builds' artifacts still upload,
  but check `launch.txt` rather than trusting the step's green tick.

## 5. Artifacts

Upload logs, `products.txt` (embedded frameworks, `Info.plist` keys,
`otool -L`), crash reports and screenshots with `actions/upload-artifact`.
Do not upload binaries unless needed.

## 6. Not yet covered

Signing with a distribution certificate and provisioning profiles stored as
encrypted secrets, archive/export of an `.ipa`, and upload to TestFlight with
an App Store Connect API key. These belong to the next phase.
