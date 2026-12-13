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
   `release@18.0.255` (commit `1678290c`), pinning Reachability 5.2.4,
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

_To be filled in after the first run._

## Licence

Keyman is © SIL International, MIT licence:
<https://github.com/keymanapp/keyman/blob/master/LICENSE.md>.
