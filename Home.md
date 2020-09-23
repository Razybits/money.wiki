# Welcome to the Money wiki

Money is a **basic income & expense tracker, a budget manager focused on simplicity**. The app helps users to record their daily transactions and review effortlessly their financial data daily, weekly and monthly. Adding transactions is extremely fast and fun because of the nice animations.

The app is **focused on privacy**, it stores the data safely in Apple servers using [iCloud](https://www.icloud.com) and secure access using technologies like Keychain, Face ID and Touch ID provided by the system (iOS/iPadOS). Unlike many other financial apps, the app doesn't require an account creation. The user "account" is the Apple ID that's already signed into the device.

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

## Future features roadmap

 - macOS and iPadOS support.
 - Export data as a .pdf, image or text (`.csv`).
 - Receipt reader using CoreVision.
 - Monthly and/or weekly budgets.
 - Better analytics and monthly reports.
 - Track subscriptions (for apps, services, gyms, etc.).
 - Support of different currencies than the system.
 - Add images, location, rich links and more to transactions for more detailed information.

## Implementation details

 - Code: The app is 4 years old and was implemented using [Swift](https://developer.apple.com/swift/) and [Xcode](https://developer.apple.com/xcode/).
 - Database: initially, the data was stored locally using [Realm](https://realm.io/docs/swift/latest/) but, since we wanted to enable iCloud synchronization, we decided to upgrade the whole app and use [CoreData](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/CoreData/index.html) with CloudKit support.
 - Database model:
  - 
 - Localization: includes English and Portuguese, and the project is prepared to receive other translations.
 - Interface: some parts of the UI is implemented using SwiftUI and others using the Interface Builder.
 - Dependencies:
    - CocoaPods:
     - SwiftDate
     - STRegex
     - PremierKit
     - SwiftyAttributes
     - Dodo
     - QuickActions
     - WSLogger
    - Carthage:
     - realm/Realm
     - ReactiveX/RxSwift
     - whitesmith/WSPopup
     - kishikawakatsumi/KeychainAccess
 - Test suite: project includes unit tests of the business logic and core functionality.

## Stack

 - Swift 5.3
 - SwiftUI 2.0
 - Minimum deployment target is iOS 14
 - (Legacy) [Realm](https://realm.io/docs/swift/latest/) library but 

## Requirements

 - Apple Developer account
 - CocoaPods v1.8+
 - Carthage
 - Xcode 12+
 - iOS 14+

## Getting Started

1. Install [CocoaPods](https://github.com/CocoaPods/CocoaPods) (v1.8 or greater) and run `pod install`.
2. Install [Carthage](https://github.com/Carthage/Carthage) (v0.33 or greater) and run `carthage update --platform iOS`.
3. Install [SwiftGen](https://github.com/SwiftGen/SwiftGen) (v6 or greater) and run `swiftgen`.
4. Open the `.xcworkspace` file. (i.e. `Money.xcworkspace`).
5. Set up Apple Developer account, change signing and entitlements based on your preferences.

> We are always available on helping you setting up the project. Please contact us if you having trouble running the app in the simulator or your iPhone.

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

## Live

The app is available in the [App Store](https://itunes.apple.com/pt/app/money-the-fastest-expense-tracker/id1076339783?l=en). If you want to test the app first, then please request us a promo code using your email contact.

## Documentation

You can see the full wiki at:

## Acknowledgements

### Before purchasing

Please check the documentation and test the app. Be aware that it requires knowledge on specific technology

### If you have trouble

Contact us if you find any issue or you have doubts on something. The app have been fully tested several times but it may have bugs, if a crash occurs, we are happy to solve them. Just contact us.