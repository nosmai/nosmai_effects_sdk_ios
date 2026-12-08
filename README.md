# Nosmai Effects SDK for iOS

[![iOS 15+](https://img.shields.io/badge/iOS-15%2B-blue)](https://developer.apple.com/ios/)
[![Native SDK 3.0.8](https://img.shields.io/badge/native%20SDK-3.0.8-blue)](../../releases/tag/v3.0.8)
[![Architecture arm64](https://img.shields.io/badge/architecture-arm64-lightgrey)](https://developer.apple.com/documentation/xcode/build-settings-reference)

Nosmai Effects SDK for iOS is a real-time iOS camera effects SDK for AR face
filters, beauty filters, virtual makeup, face reshaping, background replacement,
interactive camera games, photo capture, filtered video recording, and live
streaming integrations.

It is designed for native iPhone and iPad camera, social media, video,
live streaming, video chat, virtual makeup, and branded AR applications.

Install the `NosmaiCameraSDK` CocoaPod or embed the release framework manually. [Installation guide](https://nosmai.com/docs/effects/installation/ios/) · [Camera quickstart](https://nosmai.com/docs/effects/quickstart/ios/) · [API reference](https://nosmai.com/docs/effects/reference/api/ios/)

## Main features

| Capability | iOS SDK features |
| --- | --- |
| Real-time camera filters | GPU-accelerated preview, LUT filters, color grading, brightness, contrast, hue, saturation, RGB, and white balance |
| Beauty filters | Skin smoothing, skin whitening, sharpening, teeth whitening, and adjustable intensity |
| Virtual makeup | Lipstick, blusher, eyeshadow, eyelashes, eyebrows, and eye color |
| Face reshape | Face slimming plus adjustable eyes, nose, chin, jaw, lips, forehead, and brows |
| AR face effects | Face-tracked 2D and 3D masks, stickers, particles, animations, and protected external filters |
| Background effects | Background segmentation, blur, solid color, image, video, and external background filters |
| Local and cloud effects | Bundled external filters and a cloud catalog for browsing, downloading, caching, applying, and removing filters |
| Interactive camera games | Exclusive `.nosmai` games with normalized tap input, lifecycle handling, and game events |
| Capture and recording | Processed photo capture, filtered video recording, and camera lifecycle controls |
| Live streaming | Processed pixel-buffer output for authorized live-streaming and custom-render integrations |

## Built for

- Camera, photo, and video applications
- Social, live-streaming, and video-chat experiences
- Virtual makeup and beauty experiences
- Branded AR effects and interactive campaigns
- Tap-based camera games and gamified campaigns
- Background blur, replacement, and segmentation

## On-device processing

Effects and camera frames are processed on the device for responsive previews.
Internet access may still be required for licensing and cloud-delivered external filters.

## Requirements

| Item | Requirement |
| --- | --- |
| Native SDK version | `3.0.8` |
| CocoaPod version | `3.0.8` |
| Minimum iOS version | iOS 15.0 |
| Supported architecture | Physical arm64 device |
| Binary | Dynamic `nosmai.framework` |

The current framework does not include an iOS Simulator slice. A valid Nosmai
commercial license and license key are required.

## CocoaPods

Add the tagged Nosmai podspec to your Podfile and run `pod install`. CocoaPods Trunk is read-only, so this release is distributed through Nosmai’s GitHub repository.

```ruby
pod 'NosmaiCameraSDK', :podspec => 'https://raw.githubusercontent.com/nosmai/nosmai_effects_sdk_ios/v3.0.8/NosmaiCameraSDK.podspec'
```

## Upgrading from 3.0.7

Apps that used debug filter discovery should use `getFilters` for typed filter information or `getLocalFilters` for dictionary results. The SDK also removes development-only logging, reshape diagnostics, and reflection and lighting overrides.

See the [changelog](CHANGELOG.md) for camera, recording, beauty and avatar updates.

## Download

Download `nosmai.framework.zip` and `SHA256SUMS` from the
[3.0.8 release](https://github.com/nosmai/nosmai_effects_sdk_ios/releases/tag/v3.0.8).

| Artifact | Size | SHA-256 |
| --- | ---: | --- |
| `nosmai.framework.zip` | 24,785,773 bytes (23.6 MiB) | `38ce978a027561dc6baacbcc37bd56daa2726b01e646b8787684a6822298f4bc` |

Verify the archive before integration:

```bash
shasum -a 256 -c SHA256SUMS
```

## Support

Contact Nosmai for commercial licensing, integration assistance, and support.

## License

Nosmai Effects SDK is proprietary commercial software. Public access to this
repository or its release assets does not grant a license to use, modify,
redistribute, sublicense, reverse engineer, or resell the SDK.

See [LICENSE](LICENSE) for the complete proprietary notice. Third-party
components remain subject to their respective license terms.
