> <span style="background-color: #FFFF00"> **_NOTE:_** A 2.5.13 Legacy SDK update is available as a code-signed build with a PrivacyInfo.xcprivacy file.</span>

## 2.5.15
**Release Date: Apr 28, 2025**
- Enable in-line video playback in surveys.

## 2.5.14
**Release Date: Nov 8, 2024**
- Improve internal logging.

## 2.5.13
**Release Date: May 16, 2024**
- Orientation update.
- Remove deprecated iOS functions usage.
- Update deployment target SDK to iOS 12.

## 2.5.12
**Release Date: Apr 23, 2024**
- Orientation update.

## v2.5.11
**Release Date: Apr 1, 2024**
- Signed xcframework.
- PrivacyInfo.xcprivacy file.

## v2.5.10
**Release Date: Feb 5, 2024**
- Bug fixes.

## v2.5.9
**Release Date: Dec 15, 2023**
- Support offers.

## v2.5.8
**Release Date: Mar 14, 2023**
- Improved stability.
- Fix a rare memory access crash.
- Include dSYMs.

## v2.5.7
**Release Date: Feb 21, 2023**
- Improved stability.
- Fix a rare memory access crash.

## v2.5.6
**Release Date: Jan 23, 2023**
- Improved stability.
- Fix a potential crash in an API handler.
- Per Apple guidelines we have removed build support for arm7 and 32bit.

## v2.5.5
**Release Date: Dec 13, 2022**
- Fix a crash that could occur due to internally referencing a deallocated placement.

## v2.5.4
**Release Date: Nov 15, 2022**
- Add isEventAvailable call to TRPlacement.

## v2.5.3
**Release Date: Oct 19, 2022**
- Remove warnings.

## v2.5.2
**Release Date: Oct 17, 2022**
- Improved orientation check when displaying event interstitial.

## v2.5.1
**Release Date: Oct 17, 2022**
- Fix Reachability class name collision.

## v2.5.0
**Release Date: Oct 14, 2022**
- New interstitial display event feature.
- Removed deprecated SDK interfaces.
- Removed navigation bar styling interfaces.
- Additional validity checks in network API call.

## v2.4.2
**Release Date: Mar 17, 2022**
- Fix for potential missed reward.
- Fix for offer staying unavailable after showing it.
- Navigation bar styling fix.

## v2.4.1
**Release Date: Jan 13, 2022**
- Improved stability.
- Removed usage of deprecated iOS functions.
- Fixed an issue that caused a run-away cache.
- Fixed a compatibility issue with pure Swift projects.

## v2.4.0
**Release Date: Nov 4, 2021**
- Fix NSKeyedArchiver mutating-array crash.
- Deprecated a TapResearch interface method.

## v2.3.1, v2.3.1u
**Release Date: Sep 20, 2021**
- Fix crash related to not setting player user identifier and setting it too late.

## v2.3.0
**Release Date: Aug 18, 2021**
- SDK gets and caches placements internally.
- New delegates to update availability of placements.
- Deprecated some TapResearch interface methods.
- Improve web URL error logging.

## v2.3.0u
**Release Date: Aug 24, 2021**
- SDK gets and caches placements internally.
- New delegates to update availability of placements.
- Deprecated some TapResearch interface methods.
- Improve web URL error logging.
- Framework instead of xcframework.

## v2.2.2
**Release Date: Jul 22, 2021**
- Guard against a possible crash when storing an internal array.

## v2.2.1
**Release Date: Jun 29, 2021**
- Fix a caching issue.

## v2.2.0
**Release Date: Jun 14, 2021**
- Instant rewards when closing survey screen.
- Reduced framework size.
- Improved networking code.

## v2.1.5
**Release Date: Mar 19, 2021**
- Correct behavior of SDK when app moves from background to foreground.

## v2.1.4
**Release Date: Oct 9, 2020**
- Remove arm slice from simulator fat binary in xcframework.
- Set base deploy to iOS 9.0.

## v2.1.3
**Release Date: Oct 2, 2020**
- Add arm64 to simulator fat binary in xcframework.

## v2.1.3-beta2
**Release Date: Oct 1, 2020**
- Changes to xcframework.

## v2.1.3-beta
**Release Date: Sep 29, 2020**
- Change to xcframework.

## v2.1.2
**Release Date: Sep 25, 2020**
- Remove AppTrackingTransparency.

## v2.1.1
**Release Date: Aug 25, 2020**
- Fix framework build to work with Xcode12/iOS12 simulator

## v2.1.0
**Release Date: Aug 25, 2020**
- Quietly query AppTrackingTransparency for IDFA access
- Requires Xcode12 with iOS14 SDK

## v2.0.12
**Release Date: Aug 25, 2020**
- Added Remote error logging
- Fixed URL creation crash on nil cp_identifier

## v2.0.11
**Release Date: Jul 22, 2020**
- Fix crash on abandon

## v2.0.10
**Release Date: Jul 1, 2020**
- Custom placement parameters
- Orientation adjustments for survey view
- SDK exception logging

## v2.0.9
**Release Date: Oct 8, 2019**
- Fix iOS 13 dialog type
- Fix session identifier cookie storage

## v2.0.8
**Release Date: Jan 24, 2019**
- Handle surveys without secure connection

## v2.0.7
**Release Date: Dec 10, 2018**
- Fix a Swift compilation issue

## v2.0.6
**Release Date: Dec 8, 2018**
- Display a close button before the wall is loaded

## v2.0.5
**Release Date: Oct 29, 2018**
- Support more survey providers
- Better exception reporting and handling
- Bug fixes

## v2.0.4
**Release Date: Aug 20, 2018**
 - Survey routers fixes

## v2.0.3
**Release Date: Jul 6, 2018**
- Support Pure Spectrum surveys

## v2.0.2
**Release Date: Jun 29, 2018**
- Send a placement response when the SDK isn't ready
- Bug fixes

## v2.0.1
**Release Date: Apr 25, 2018**
- `hasHotSurvey` placement attribute

## v2.0.0
**Release Date: Apr 10, 2018**
**Version v2.0.0 isn't backward compatiable and will require code changes from previous versions**

- Introducing TRPlacement to evaluate availability and to display the survey wall
- Introducing TRReward to handle in app rewards
- Bug fixes