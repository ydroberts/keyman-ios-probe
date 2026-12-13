# keyman-ios-probe

A compatibility probe: does Keyman's own system-keyboard sample (**KMSample2**)
build, unchanged and unsigned, with the official **Keyman Engine for iOS
18.0.255** and the Xcode version Apple currently requires for App Store uploads
(Xcode 26 / iOS 26 SDK)?

This repository contains **only** a GitHub Actions workflow and this README.
It contains no app code, no keyboards other than those shipped in Keyman's
public sample, and no signing material. Nothing is signed or published.

## What the workflow does

[`.github/workflows/probe.yml`](.github/workflows/probe.yml), on a GitHub-hosted
`macos-26` runner, once with Xcode 26.6 (runner default) and once with
Xcode 26.3 (the Xcode Keyman used to build the engine):

1. Downloads `keyman-engine-ios-18.0.255.zip` from `downloads.keyman.com` and
   verifies it against Keyman's published MD5 and a recorded SHA-256.
2. Fetches `Cartfile` / `Cartfile.resolved` from the Keyman source at tag
   `release@18.0.255` (commit `0feafb7e`), pinning Reachability 5.2.4,
   DeviceKit 5.7.0, sentry-cocoa 8.58.0 and ZIPFoundation 0.9.20.
3. Builds those dependencies with Carthage, using the same command as Keyman's
   `ios/build.sh`: `carthage build --use-xcframeworks --no-use-binaries --platform iOS`.
4. Copies `KeymanEngine.xcframework` next to the sample, as Keyman's
   `samples/common.inc.sh` does.
5. Builds KMSample2 (app + `SWKeyboard` keyboard extension) for device,
   unsigned, and for the simulator.
6. Records product details (embedded frameworks, minimum iOS, SDK, extension
   `Info.plist`, linked libraries).
7. Launches the sample in the simulator as a runtime-linking check and takes a
   screenshot.

Results are uploaded as workflow artifacts (kept 30 days).

## Cost

Standard GitHub-hosted macOS runners are free for public repositories.

## Facts recorded before the first run (2026-12-12)

- Engine zip: 8,022,894 bytes; MD5 `d0c95fdc1003b7fe73dd867d52bf4f22` (matches
  Keyman's published value); SHA-256
  `05ca550322f76538dd6dbed6477ad76ada3dfc4bde968f63380c4320e9a0b449`.
- `KeymanEngine.framework`: built with Xcode 26.3 (`DTXcode 2630`), SDK
  `iphoneos26.2`, Swift 6.2.4 with library evolution (`.swiftinterface` files
  present), minimum iOS 15.6.
- The engine zip includes the samples, but **not** the four dependency
  frameworks (Sentry, DeviceKit, Reachability, ZIPFoundation); they must be
  built or supplied separately.
- KMSample2's keyboard extension sets `RequestsOpenAccess = true`.

## Results

Runs on 2026-12-13 (UTC), GitHub-hosted `macos-26` arm64, macOS 26.7.3:

| Run | Purpose | Result | Wall time |
|---|---|---|---|
| 49054556186 | first attempt | failed in 13 s: pinned the annotated **tag object** SHA instead of the commit it points to (raw URL 404) | 0:19 |
| 49054672165 | build | both jobs: Carthage, device and simulator builds **succeeded** | 15:59 |
| 49056179439 | launch diagnosis | builds succeeded again; captured the simulator crash report | 17:40 |
| 49058151697 | ad-hoc simulator signing, strict launch test (Xcode 26.6 only) | builds succeeded; signatures valid; app started and ran Keyman start-up, then left the foreground within 5 s; **launch test FAILED** (correctly reported) | 14:36 |

Compilation (both runs, both Xcode versions):

| | Xcode 26.6 (17F113), iOS SDK 26.5, Swift 6.3.3 | Xcode 26.3 (17C529), iOS SDK 26.2, Swift 6.2.4 |
|---|---|---|
| Carthage dependencies | built (≈9.5 min) | built (≈8 min) |
| KMSample2 device build, unsigned | **BUILD SUCCEEDED** (≈50 s) | **BUILD SUCCEEDED** (≈30 s) |
| KMSample2 simulator build | **BUILD SUCCEEDED** | **BUILD SUCCEEDED** |
| Build warnings | 7, none from Keyman code (manual target order, run-script outputs, SwiftLint absent, AppIntents metadata) | same |

So the prebuilt engine (made with Xcode 26.3, Swift 6.2.4, library evolution)
is consumed without error by Xcode 26.6 / Swift 6.3.3.

Products: `KMSample2.app` 21 MB, of which the `SWKeyboard.appex` extension is
5.3 MB; embedded frameworks DeviceKit, KeymanEngine, Reachability, Sentry,
ZIPFoundation; minimum iOS 15.6; iPhone and iPad (`UIDeviceFamily` 1, 2).

Simulator launch, run 49056179439 (signing disabled): the loader killed the
app before any app code ran: `SIGKILL (Code Signature Invalid)`, namespace
`CODESIGNING`, in `dyld_sim`. Cause: with `CODE_SIGNING_ALLOWED=NO`, the
frameworks embedded with *Remove headers on copy* are modified but not
re-signed, and Apple-silicon simulators enforce signatures. Not an engine or
Xcode incompatibility.

Simulator launch, run 49058151697 (ad-hoc signing, `CODE_SIGN_IDENTITY=-`):
- `codesign --verify --deep --strict` passes; every embedded framework and the
  keyboard extension is signed ad hoc.
- No crash report, no "Library not loaded", "Symbol not found" or signature
  errors.
- The app ran: within 1.6 s the log shows the Keyman engine installing the
  sample keyboard into the App Group container, loading KeymanWeb, and logging
  `hasFullAccess: false`, `KeymanWebViewController initKeyboardSize`.
- Then the app left the foreground (home screen at 5 s and 30 s; not listed by
  `launchctl` at 30 s), with no termination message in the app's own log.
- Most likely cause, not yet proven: the probe launched the app with
  `simctl launch --console-pty` in a detached background shell. That ties the
  app's lifetime to the `simctl` process, which exits when it has no terminal
  input. Next run: launch without `--console-pty` and capture the system log
  around the app, including SpringBoard and RunningBoard termination reasons.

Runner usage: about 74 macOS runner-minutes in total (4 runs). Cost: $0 (standard
runners are free for public repositories). The same minutes in a private
repository would be about $4.60 at $0.062/min, inside the free plan's $12
monthly allowance.

See [PROCEDURE.md](PROCEDURE.md) for the reusable procedure.

## Licence

Keyman is © SIL International, MIT licence:
<https://github.com/keymanapp/keyman/blob/master/LICENSE.md>.
