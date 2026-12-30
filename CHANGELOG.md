
## 4.0.1
* Allow `meta` 1.18, so the package installs on Flutter 3.44 as intended
* Test against Flutter 3.50 and Android Gradle Plugin 9.3.1. The minimum stays at Flutter 3.44
* Android: use the current Gradle DSL in the plugin's `build.gradle`
* Example: build with built-in Kotlin, move to `material_ui` and `cupertino_ui`, and drop CocoaPods. The example now needs Flutter 3.47

## 4.0.0
* **BREAKING CHANGE**: Require Flutter 3.44, Dart 3.12, Android 7.0 (API 24) and iOS 13
* **BREAKING CHANGE**: Talk to the platform through Pigeon instead of the `plugins.chizi.tech/carrier_info` method channel. Public models and defaults are unchanged, but tests that mocked the old channel need to mock the Pigeon channels
* Migrate the Android plugin to built-in Kotlin, so apps can build on Android Gradle Plugin 9 (fixes #47)
* Support Swift Package Manager on iOS. CocoaPods keeps working
* Add `CarrierInfo.getSummary()`, which returns the carrier details both platforms report
* Android: report `5G` on 5G NSA networks, and add `displayNetworkType`, `signalLevel`, `signalDbm`, `simCarrierId`, `simCarrierIdName`, `networkOperator`, `isNetworkRoaming`, `simSlotIndex` and `isUsingNonTerrestrialNetwork` to `TelephonyInfo`
* Android: add `activeDataSubscriptionId` and `isEsimEnabled` to `AndroidCarrierData`, and `portIndex` to `SubscriptionsInfo`
* Android: read each SIM through its own subscription on dual-SIM phones
* Android: a missing permission now empties only the fields that need it instead of failing the whole call
* Android: return empty `mobileCountryCode` and `mobileNetworkCode` instead of failing when no SIM is present
* Android: remove the permission-result listener, so host apps keep their own permission results after a configuration change
* iOS: add `dataServiceIdentifier` and `cellularDataRestriction` to `IosCarrierData`, and `isExpensive`, `isConstrained` and `usesCellular` to `NetworkStatus`
* iOS: fill the top-level `supportsEmbeddedSIM` field, which was never set. Apple only returns `true` to carrier apps with the carrier entitlement
* iOS: remove a debug print that ran at startup on iOS 16+
* Parse a missing `subscriptionsInfo` or `telephonyInfo` list as empty instead of throwing
* Add tests for the models, the Pigeon bridge and the summary
* Add `flutter_lints` and fix the example app's broken widget test

## 3.0.3
* **NEW FEATURES**: Enhanced iOS implementation with comprehensive CoreTelephony data
* Add `isSIMInserted` detection for all iOS versions
* Add `subscriberInfo` with subscriber count, identifiers, and carrier tokens
* Add `cellularPlanInfo` with dedicated eSIM support detection
* Add `networkStatus` with real-time network connectivity information
* Enhanced dual SIM support with proper subscriber counting
* Add new iOS models: `SubscriberInfo`, `CellularPlanInfo`, `NetworkStatus`
* Updated example app to showcase all new iOS features with organized sections
* Updated README with comprehensive iOS features documentation and usage examples
* Improved iOS version detection and capability handling
* All new features work across iOS versions with proper fallbacks

## 3.0.2
* **BREAKING CHANGE**: Handle CTCarrier deprecation in iOS 16.0+
* Add proper iOS version detection and fallback mechanisms
* Most carrier-specific information (carrierName, mobileCountryCode, etc.) will return nil on iOS 16.0+ due to Apple's deprecation of CTCarrier APIs
* Add comprehensive documentation about iOS 16.0+ limitations
* Radio access technology information still works as it doesn't rely on deprecated CTCarrier APIs
* Add _ios_version_info field to help developers detect iOS version and handle limitations
* Add deprecation warnings and notices in iOS implementation
* Update README with detailed iOS limitations section and technical references

## 3.0.1
* Fix JVM target compatibility issues with Java 17
* Fix Kotlin compilation errors and null safety issues
* Fix syntax errors in networkGeneration function
* Improve Android build configuration for modern Android development

## 3.0.0
* Breaking changes for android 10 and below as Telephony is no longer supported by them 
* Removal of permission checking from package, you'll need to manage permission on the mobile end 

## 2.0.8
* Breaking changes for Multi sim suport
* Syntax clean up

## 2.0.6
* Add support for Flutter 2.17.0 (Stable channel)
* Syntax clean up

## 2.0.5-beta.2.13.0
* Add support for Flutter 2.13.0 (Beta channel) [slightfoot](https://github.com/slightfoot)

## 2.0.5
* fix: request permissions before getting data from the app, added documentation for cid and lac  by [nicolaspernoud](https://github.com/nicolaspernoud)

## 2.0.4
* Merged PRs to add 5G functionality & fix permission issue

## 2.0.3
* Merged PRs to add 5G functionality & fix permission issue

## 2.0.2
* Fixed android bug
## 2.0.1
* Add pub.dev badge to readme 
* Fix compilation issue 
* bug: fix carrierName typo
* Updated Contribution section in Readme 

## 2.0.0
* Added null-saftey

## 1.0.0
* Initial release.
