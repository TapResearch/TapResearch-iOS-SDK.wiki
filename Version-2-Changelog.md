# Changelog

> <span style="background-color: #FFFF00"> **_NOTE:_** A 2.5.13 Legacy SDK update is available as a code-signed build with a PrivacyInfo.xcprivacy file.</span>

## 2.5.14
- Improve internal logging.

## 2.5.13
- Orientation update.
- Remove deprecated iOS functions usage.
- Update deployment target SDK to iOS 12.

## 2.5.12
- Orientation update.

## v2.5.11
- Signed xcframework.
- PrivacyInfo.xcprivacy file.

## v2.5.10
- Bug fixes.

## v2.5.9
- Support offers.

## v2.5.8
- Improved stability.
- Fix a rare memory access crash.
- Include dSYMs.

## v2.5.7
- Improved stability.
- Fix a rare memory access crash.

## v2.5.6
- Improved stability.
- Fix a potential crash in an API handler.
- Per Apple guidelines we have removed build support for arm7 and 32bit.

## v2.5.5
- Fix a crash that could occur due to internally referencing a deallocated placement.

## v2.5.4
- Add isEventAvailable call to TRPlacement.

## v2.5.3
- Remove warnings.

## v2.5.2
- Improved orientation check when displaying event interstitial.

## v2.5.1
- Fix Reachability class name collision.

## v2.5.0
- New interstitial display event feature.
- Removed deprecated SDK interfaces.
- Removed navigation bar styling interfaces.
- Additional validity checks in network API call.

## v2.4.2
- Fix for potential missed reward.
- Fix for offer staying unavailable after showing it.
- Navigation bar styling fix.

## v2.4.1
- Improved stability.
- Removed usage of deprecated iOS functions.
- Fixed an issue that caused a run-away cache.
- Fixed a compatibility issue with pure Swift projects.

## v2.4.0
- Fix NSKeyedArchiver mutating-array crash.
- Deprecated a TapResearch interface method.

## v2.3.1, v2.3.1u
- Fix crash related to not setting player user identifier and setting it too late.

## v2.3.0
- SDK gets and caches placements internally.
- New delegates to update availability of placements.
- Deprecated some TapResearch interface methods.
- Improve web URL error logging.

## v2.3.0u
- SDK gets and caches placements internally.
- New delegates to update availability of placements.
- Deprecated some TapResearch interface methods.
- Improve web URL error logging.
- Framework instead of xcframework.

## v2.2.2
- Guard against a possible crash when storing an internal array.

## v2.2.1
- Fix a caching issue.

## v2.2.0
- Instant rewards when closing survey screen.
- Reduced framework size.
- Improved networking code.

## v2.1.5
- Correct behavior of SDK when app moves from background to foreground.

## v2.1.4
- Remove arm slice from simulator fat binary in xcframework.
- Set base deploy to iOS 9.0.

## v2.1.3
- Add arm64 to simulator fat binary in xcframework.

## v2.1.3-beta2
- Changes to xcframework.

## v2.1.3-beta
- Change to xcframework.

## v2.1.2
- Remove AppTrackingTransparency.

## v2.1.1
- Fix framework build to work with Xcode12/iOS12 simulator

## v2.1.0
- Quietly query AppTrackingTransparency for IDFA access
- Requires Xcode12 with iOS14 SDK

## v2.0.12
- Added Remote error logging
- Fixed URL creation crash on nil cp_identifier

## v2.0.11
- Fix crash on abandon

## v2.0.10
- Custom placement parameters
- Orientation adjustments for survey view
- SDK exception logging

## v2.0.9
- Fix iOS 13 dialog type
- Fix session identifier cookie storage

## v2.0.8
- Handle surveys without secure connection

## v2.0.7
- Fix a Swift compilation issue

## v2.0.6
- Display a close button before the wall is loaded

## v2.0.5
- Support more survey providers
- Better exception reporting and handling
- Bug fixes

## v2.0.4
 - Survey routers fixes

## v2.0.3
- Support Pure Spectrum surveys

## v2.0.2
- Send a placement response when the SDK isn't ready
- Bug fixes

## v2.0.1
- `hasHotSurvey` placement attribute

## v2.0.0
**Version v2.0.0 isn't backward compatiable and will require code changes from previous versions**

- Introducing TRPlacement to evaluate availability and to display the survey wall
- Introducing TRReward to handle in app rewards
- Bug fixes