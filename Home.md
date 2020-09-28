![Cover](https://github.com/Razybits/razybits.github.io/blob/master/assets/images/money-cover.png?raw=true)

# Welcome to the Money wiki

Money is a **basic income & expense tracker, a budget manager focused on simplicity**. The app helps users record their daily transactions and review their financial data daily, weekly, and monthly. Adding transactions is extremely fast and fun because of the excellent animations.

The app is **focused on privacy**. It stores the data safely in Apple servers using [iCloud](https://www.icloud.com) and it offers secure access using technologies like Keychain, Face ID and Touch ID provided by the system (iOS/iPadOS). Unlike many other financial apps, the app doesn't require account creation. The user "account" is the Apple ID that's already signed into the device.

## Key features

 - **NEW** iOS 14 configurable widget: Financial Insights.
 - **NEW** iOS 13 Dark mode.
 - Intuitive and easy to use interface.
 - Categorize transactions and mark them using hashtags.
 - Basic analytics.
 - Search transactions effectively by name, notes or hashtags.
 - System currency and regional settings support.
 - iCloud sync support.
 - Privacy-Focused.
 - Dynamic type accessibility support.
 - Screen lock (Keychain Passcode + Touch ID + Face ID).
 - App Icon shortcut's.

## Future features

**Roadmap:**

 - macOS and iPadOS support.
 - Export data as a .pdf, image or text (`.csv`).
 - Receipt reader using CoreVision.
 - Monthly and/or weekly budgets.
 - Better analytics and monthly reports.
 - Track subscriptions (for apps, services, gyms, etc.).
 - Support different currencies than the system.
 - Add images, location, rich links and more to transactions for more detailed information.

## Implementation details

 - **Code:** the app is 4 years old and is implemented in [Swift](https://developer.apple.com/swift/). The IDE used is [Xcode](https://developer.apple.com/xcode/).
 - **Architecture:** follows a Reactive MVVM architecture where each screen has its own view model decoupled from the model and the view.
 - **Database:** initially, the data was stored locally using [Realm](https://realm.io/docs/swift/latest/) but, since we wanted to enable iCloud synchronization, we decided to upgrade the whole app and use [CoreData](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/CoreData/index.html) with [CloudKit](https://developer.apple.com/icloud/cloudkit/) support.
 - **Database model:**
   - Category (has a name, icon and color)
   - Transaction (can only be assigned to one Category but can handle multiple Article's and multiple Tag's)
   - Article (i.e.: transaction X is a Amazon purchase, then the article is what was bought: `SSD disk 512GB`)
   - Tag (i.e.: `#vacations2020`)
 - **Localization:** includes English and Portuguese, and the project is prepared to receive other translations.
 - **Interface:** some parts of the UI is implemented using SwiftUI and others using Interface Builder.
 - **Dependencies:**
    - [CocoaPods](https://cocoapods.org):
      - [SwiftDate](https://github.com/malcommac/SwiftDate) (used to manipulate the date interval for each filter, i.e., current week based on the device time zone)
      - [STRegex](https://github.com/sharplet/Regex) (easy to use regular expression parser used in storing a custom date interval in the `UserDefaults`)
      - [PremierKit](https://github.com/ricardopereira/PremierKit) (a bunch of reusable system helpers)
      - [SwiftyAttributes](https://github.com/eddiekaiger/SwiftyAttributes) (a convenience `NSAttributedString` helper)
      - [Dodo](https://github.com/evgenyneu/Dodo) (used to display error messages)
      - [QuickActions](https://github.com/ricardopereira/QuickActions) (used to setup the app icon shortcut to create transactions)
      - [WSLogger](https://github.com/whitesmith/WSLogger) (used to log messages with level of severity, i.e., debug, info, warning, error)
    - [Carthage](https://github.com/Carthage/Carthage):
      - [ReactiveX/RxSwift](https://github.com/ReactiveX/RxSwift) (used to enable easy composition of asynchronous operations and event/data streams)
      - [whitesmith/WSPopup](https://github.com/whitesmith/WSPopup) (used to show popups, flexible way to show a view to the screen)
      - [kishikawakatsumi/KeychainAccess](https://github.com/kishikawakatsumi/KeychainAccess) (a simple Swift wrapper for Keychain)
 - **Test suite:** the project includes unit tests and integration tests of the business logic and core functionalities.

## Stack

 - Swift 5.3
 - SwiftUI 2.0
 - Minimum deployment target is iOS 14
 - iCloud
 - CoreData
 - Keychain
 - Widgets
 - Siri Intent Extension

## Requirements

 - Apple Developer account.
 - [CocoaPods](https://cocoapods.org) v1.8 or greater.
 - [Carthage](https://github.com/Carthage/Carthage) v0.33 or greater.
 - [SwiftGen](https://github.com/SwiftGen/SwiftGen) v6.0 or greater.
 - Xcode 12+
 - iOS 14+

## Getting Started

1. Install [CocoaPods](https://github.com/CocoaPods/CocoaPods) and run `pod install`.
2. Install [Carthage](https://github.com/Carthage/Carthage) and run `carthage update --platform iOS`.
3. Rename `your.domain.Money` to use your domain. (i.e.: `com.razybits.Money`):
   - `Money.xcodeproj/project.pbxproj`
   - `Money/CloudKit/CloudKit.swift`
   - `Money/Constants.swift`
   - `Money/Info.plist`
   - `Money/Money.entitlements`
   - `MoneyIntentExtension/MoneyIntentExtension.entitlements`
   - `MoneyWidgets/MoneyWidgetsExtension.entitlements`
   - `Money/Screen Lock/SecurePasscodeStore.swift`
4. Install [SwiftGen](https://github.com/SwiftGen/SwiftGen) and run `swiftgen`.
5. Open the `Money.xcworkspace ` file.
6. Set up Apple Developer account, change signing and entitlements based on your preferences.

> We are always available to help you setting up the project. Please contact us if you are having trouble running the app in the simulator or on your iPhone.

### Project structure

**Root:**

```
Cartfile
Cartfile.private
Cartfile.resolved
Components\
Money\
Money.xcodeproj
Money.xcworkspace
MoneyIntentExtension\
MoneyTests\
MoneyUITests\
MoneyWidgets\
MoneyWidgetsExtension.entitlements
Podfile
Podfile.lock
Resources\
swiftgen.yml
```

**Source code at `Money\`:**

```
AppCoordinator.swift
AppDelegate.swift
AppLogger.swift
AppVersionStatus.swift
Assets.xcassets
Categories\
Cells\
CloudKit\
Colors.xcassets
Constants.swift
CoreData\
Create Transaction\
Dialogs\
Features.swift
Generated\
Info.plist
LaunchScreen.storyboard
MainViewController.swift
MainViewController.xib
Models\
Money-Bridging-Header.h
Money.entitlements
Onboarding\
Realm (Legacy)\
Screen Lock\
Search\
Settings\
Statistics\
Styles\
SwiftUI\
Timeline\
Transactions\
User\
Utilities\
ViewModels\
Views\
en.lproj
pt-PT.lproj
```

## Live version

The app is available in the [App Store](https://itunes.apple.com/pt/app/money-the-fastest-expense-tracker/id1076339783?l=en). If you want to test the app before buying, then please request us a promo code.

## Documentation

You can see the full Wiki at [https://github.com/razybits/money/wiki](https://github.com/razybits/money/wiki).

## Acknowledgements

### Before purchasing

Please check the documentation before purchasing. Be aware that this app requires knowledge on Apple specific technologies. We can provide you some guidance but we won't accept feature or enhancement requests.

### Troubleshoot

Contact us if you find issues with the setup. The app has been fully tested several times but it may have bugs. If a crash occurs, we are happy to help you solve the issue. Just [contact us](mailto:support@razybits.com).