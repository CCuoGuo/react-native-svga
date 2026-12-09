# Changelog

## 1.0.0-beta.1 (2026-12)

### Added

- OpenHarmony adaptation: self-developed ArkTS SVGA parsing & rendering engine (zlib decompression → protobuf/JSON parsing → PixelMap decoding → per-frame matrix drawing on Canvas), no SVGAPlayer native library required ([#1](https://github.com/react-native-oh-library/react-native-svga/pull/1))
- Adapted to the RN new architecture (Codegen Fabric component RNSVGA + TurboModule RNSVGAManager), with Autolink support ([#1](https://github.com/react-native-oh-library/react-native-svga/pull/1))
- Implemented all public SVGAView props (source/loops/clearsAfterStop/currentState/toFrame/toPercentage/onFinished/onFrame/onPercentage) ([#1](https://github.com/react-native-oh-library/react-native-svga/pull/1))
- Implemented SVGAView instance methods (load/startAnimation/pauseAnimation/stopAnimation/clearAnimation/stepToFrame/stepToPercentage) ([#1](https://github.com/react-native-oh-library/react-native-svga/pull/1))
- Implemented the SVGAModule utility module (getAssets/isCached/advanceDownload; isCached/advanceDownload semantics consistent with the Android side) ([#1](https://github.com/react-native-oh-library/react-native-svga/pull/1))
- Event channel aligned with the iOS shape (onFinished/onFrame/onPercentage as three independent events; onFrame/onPercentage emitted only when the frame number changes — natural throttling) ([#1](https://github.com/react-native-oh-library/react-native-svga/pull/1))
- Local packaged asset playback: assets resolved via `getAssets(require(...))` are played on OpenHarmony through the rawfile candidate chain ([#2](https://github.com/react-native-oh-library/react-native-svga/pull/2))
- Test demo configuration: RN 0.72 / 0.77 / 0.84 example configs ([#3](https://github.com/react-native-oh-library/react-native-svga/pull/3))

### Fixed

- The JS utility module explicitly resolves the TurboModule `RNSVGAManager` in the `Platform.OS === 'harmony'` branch, avoiding the original library's Android-side empty-module-name risk; the real registered name RCTSvgaMoudle is appended to the end of the Android fallback chain ([#1](https://github.com/react-native-oh-library/react-native-svga/pull/1))
- Adjusted animation adaptation rules and dimensions (playback behavior alignment, SvgaTypes additions) ([#4](https://github.com/react-native-oh-library/react-native-svga/pull/4))
- Unified metadata, license notices and README documentation ([#6](https://github.com/react-native-oh-library/react-native-svga/pull/6))
- Tightened the `getAssets` parameter type from `number | string` to `number`: a bare string never resolved at runtime (RN `resolveAssetSource` only accepts an asset registry number or a `{uri}` object), so callers passing a string now fail at compile time instead of getting a silent empty string ([#8](https://github.com/react-native-oh-library/react-native-svga/pull/8))

## 1.0.10 (2021.5)

- Community baseline version: the upstream community version [react-native-svga@1.0.10](https://www.npmjs.com/package/react-native-svga/v/1.0.10), which serves as the baseline of this OpenHarmony adaptation package; see the upstream repository for detailed release notes
