# Changelog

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
