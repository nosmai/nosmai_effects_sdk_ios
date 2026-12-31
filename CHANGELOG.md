# Changelog

## 3.0.9-beta.1

- **Multi-face effects.** Track up to four faces on supported devices. An effect can put glasses on one person and makeup on another.
- **Face swap.** Supported effects can swap faces between two people in the same live camera view.
- **Gender-based effect targeting.** An effect can select makeup or accessories for each face based on estimated gender presentation. The model runs only when the effect requests it.
- **Avatars.** Browse avatars in the cloud catalog, adjust their position and scale, and enable audio-driven mouth movement when camera frames are unavailable. Head and neck movement and the transition back to face tracking are smoother.
- **Avatar backgrounds.** Use an image, a local video or a solid color behind an avatar.
- **Beauty and makeup.** Improved lipstick stability during speech and in close-ups, refined foundation coverage, and added lip liner, gloss, glass, shimmer, metallic finishes and new eyeliner styles.
- **Hand tracking and gestures.** Track both hands and trigger effects with gestures such as a thumbs-up or an open palm. Improved left and right hand alignment in the mirrored front-camera view.
- **Hair and background effects.** Updated person segmentation for background effects. Supported older iPhones use a lighter model for hair coloring.
- **Face stickers and AR.** Fit, move, resize and rotate multiple stickers, including separate stickers for the left and right eyes.
- **Interactive effects.** Effects and games can respond to blinks, head shakes, taps and double taps.
- **3D accessory motion.** Earrings and other supported accessories swing as the head moves. Collision support helps keep them from passing through the face.
- **Face sculpting.** Supported masks and accessories can follow a reshaped face.
- **Skin-aware effects.** Custom filters can apply color or lighting to skin on the primary face while preserving the eyes and lips.
- **Beauty preparation.** Apps can call `NosmaiBeauty.prepare()` from a background thread after SDK initialization to prepare makeup resources before the first use.
- **Capture orientation.** Choose portrait or landscape for the preview, photos and recordings. The selected orientation carries over when switching cameras. Set it before starting a recording.
- **Recording quality.** Full HD (1080p) recordings now use a higher target bitrate to retain more detail.
- **App interruptions.** The camera, live streams and recordings now continue when Control Center or a notification banner appears.

## 3.0.8

### Camera, streaming and recording

- Fixed a freeze that could leave the live preview or stream stuck, or end an active recording, when opening Control Center or Notification Center.
- Improved switching and removal of filters and video backgrounds. Removing a filter while it loads cancels the pending application.
- Reduced face tracking and makeup processing when those effects are inactive.

### Beauty and AR effects

- Added Face Length and Head Size controls and expanded reshaping options for the eyes, nose and lips. Existing face-shaping APIs remain available.
- Eyebrow intensity, lip gloss color and makeup in external filters now more closely match their appearance in Nosmai Studio. Sharpening and hair color also render more consistently across iOS and Android.
- An active avatar can now use a solid color, an image, a video, a transparent background or live video frames as its background.

### Integration notes

- Install 3.0.8 from the tagged podspec. The [CocoaPods installation instructions](README.md#cocoapods) include the Podfile entry.
- Updated the connections used for license activation and Cloud Filters.
- Removed development-only filter discovery, logging and rendering overrides from the public SDK. Apps that used debug discovery to list bundled filters can use `getFilters` or `getLocalFilters`.

Requires a physical arm64 iPhone or iPad running iOS 15 or later.

## 3.0.7

- Improved face-tracking consistency for beauty, makeup, and combined effects.
- Improved overall performance and runtime stability.
- General reliability improvements.

## 3.0.6

- Improved beauty filter quality and visual consistency.
- Added new built-in beauty filters.
- Improved overall performance and runtime stability.

## 3.0.5

- Improved beauty-effect consistency and visual quality.
- Improved performance, stability, and reliability.

## 3.0.4

- Improved SDK performance, stability, and reliability.
