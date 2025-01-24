# Changelog

> <span style="background-color: #FFFF00"> **_NOTE:_** SDK builds from 3.2.4 and up are code-signed and include a PrivacyInfo.xcprivacy file.</span>

> <span style="background-color: #FFFF00"> **_NOTE:_** A 2.5.13 Legacy SDK update is available as a code-signed build with a PrivacyInfo.xcprivacy file.</span>

## 3.6.0--rc1
- Additional protection against possible animation crash.

## 3.6.0--rc0
- Preventative fix for possible animation crash.
- Smooth-out content dismiss animation.
- Improve internal logging.

## 3.5.2
- Fix a surveys refresh callback issue.

## 3.5.1
- Improve internal logging.

## 3.5.0
- Added new callback setters for rewards and Quick Questions.
- Updated handling of some malformed survey URLs.

## 3.4.3
- Improve internal logging.

## v3.4.2

- Improved survey inventory, stability.

## v3.4.1 (Deprecated)

- Improve error reporting from SDK to app.

## v3.4.0 (Deprecated)

- Added Survey Wall Preview feature.
- Updated anti-fraud measures.

## v3.4.0-beta01

> <span style="background-color: #FFFF00"> **_WARNING:_** This is a deprecated beta release.</span>

- Added additional reward and Quick Questions callback setters.

## v3.2.10

- Improve internal logging.
- Prevent issues on re-initialize.

## v3.2.9

- Correction to `isReady` function.

## v3.2.8

- Add `isReady` function.

## v3.2.7
- Improved internal logging.

## v3.2.6
- SDK stability improvements.
- Additional remote logging to help diagnose and improve SDK.

## v3.2.5
- Fixed display issue for banner type.
- Additional anti-fraud measures.

## v3.2.4
- Signed xcframework.
- PrivacyInfo.xcprivacy file.

## v3.2.3
- Bug fixes.

## v3.2.2
- Bug fixes.

## v3.2.1
- SDK is out of beta!

## v3.2.0-beta4
- Support offers.

## v3.2.0-beta3
- Bug fixes.

## v3.2.0-beta2
- Bug fixes.

## v3.2.0-beta2
- One xcframework for Xcode 14 and Xcode 15.
- Note: TapResearchSDK interface has been renamed to TapResearch.

## v3.2.0-beta1-15
- Built for Xcode 15.
- Add support for multiple question content type
- Add network check in showContent and canShowContent
- Introduce new error codes, improved error reporting
- Make reward callback optional (for server-to-server apps)

## v3.2.0-beta1-14
- Built for Xcode 14.
- Add support for multiple question content type
- Add network check in showContent and canShowContent
- Introduce new error codes, improved error reporting
- Make reward callback optional (for server-to-server apps)

## v3.1.0-beta8
- Support offers.

## v3.1.0-beta7
- Bug fixes.

## v3.1.0-beta6
- Bug fixes.

## v3.1.0-beta5
- One xcframework for Xcode 14 and Xcode 15.
- Note: TapResearchSDK interface has been renamed to TapResearch.

## v3.1.0-beta4-15
- Built for Xcode 15.
- Versioning fix for short bundle version string

## v3.1.0-beta4-14
- Built for Xcode 14.
- Versioning fix for short bundle version string

## v3.1.0-beta3.15
- Built for Xcode 15.
- Presentation animation bug fix.
- Minor bugfixes.

## v3.1.0-beta3.14
- Built for Xcode 14.
- Presentation animation bug fix.
- Minor bugfixes.

## v3.1.0-beta2
- Minor bugfixes.

## v3.1.0-beta1
- Added sendUserAttributes interface.
- Added SDK ready callback.
- Removed usage of TRError to simplify integration.

## v3.0.0-beta3
- Tapping outside a banner dismisses the banner.

## v3.0.0-beta2
- Correct interface name.
- Update to Unity support.

## v3.0.0-beta1
### This is a breaking change
- SDK rewritten for stability, simplicity, and performance.
- Added ability for some realtime feature updates and bug fixes.
- Partial screen interstitials and banners.
- Removed the need to store placement objects.
- Improved error reporting.