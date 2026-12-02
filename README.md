# Sendbird React Native Hook + Local caching sample

Sendbird React Native sample using [Sendbird SDK](https://github.com/sendbird/sendbird-chat-sdk-javascript).

## Prerequisite

- [Node](https://nodejs.org/en/)
- [Yarn](https://yarnpkg.com//) or [NPM](https://www.npmjs.com/)
- [Cocoapods](https://cocoapods.org/)
- [XCode](https://developer.apple.com/xcode)
- [XCode Command Line Tools](https://reactnative.dev/docs/environment-setup#xcode)
- [Android Studio](https://developer.android.com/studio/) (+Android SDK/Google API)

> **Note**: Make sure you have completed the [React Native - Environment Setup](https://reactnative.dev/docs/environment-setup) instructions till "Creating a new application" step, before proceeding.

## Run the sample

1. Install required packages

```bash
yarn install
```

2. (iOS only) Pod install

```bash
cd ios
pod install
pod update
```

3. Start **Metro**, the JavaScript _bundler_ that ships _with_ React Native.

To start Metro, run the following command from the _root_ of your React Native project:

```bash
yarn start
```

4. Start your Application

```bash
#For Android
yarn android

#For iOS
yarn ios
```

## Push notifications

To receive push notifications, you'll need to configure the following:

- Modify the bundle ID and application ID of your project to match your Firebase project.
- Replace the sample app's Google service files (`google-services.json` and `GoogleService-Info.plist`) with your Firebase project files.
- Set up credentials in Sendbird Dashboard under `Settings > Chat > Push notifications`.

For more information, you can follow these setup guides:

- [FCM Setup](https://docs.sendbird.com/docs/chat/sdk/v4/android/push-notifications/managing-push-notifications/set-up-push-notifications-for-fcm)
- [APNs Setup](https://docs.sendbird.com/docs/chat/sdk/v4/ios/push-notifications/configuring-preferences/register-push-notification-credentials)

> **NOTE:**
> On Android, push notifications are delivered via FCM, while on iOS, they are delivered via APNs.
>
> In Android, notifications are sent as data-only, and only the payload is received in the background. To display this in the System notification UI, you need to use libraries like Notifee.
>
> On iOS, notifications are sent as notification with alert, and the system handles them for display in the System notification UI without additional processing. If you want to preprocess them before they are displayed, enable mutable-content settings in Sendbird Dashboard and set up [Notification-extensions](https://developer.apple.com/documentation/usernotifications/modifying_content_in_newly_delivered_notifications).

## Build with Claude Code or Codex

The [Sendbird Client Plugin](https://tools.docs.sendbird.com/plugins/client) is Sendbird's official plugin for Claude Code and Codex. It adds Sendbird Chat, UIKit, and Calls (1-to-1 voice and video calls) to iOS, Android, React, and React Native apps, writing code from Sendbird documentation and the Sendbird SDK installed in your project. Its source is at [sendbird/sendbird-client-plugin](https://github.com/sendbird/sendbird-client-plugin).

The [Sendbird CLI plugin](https://tools.docs.sendbird.com/plugins/cli) signs you in to Sendbird and manages your apps, users, and channels, and the Client Plugin can take the App ID from the app you choose there. The CLI plugin needs Node.js 22.23.4 or a later 22.x release, or 24.22.1 or a later 24.x release, and its setup installs the Sendbird CLI with npm if it is missing.

In Claude Code:

```bash
claude plugin marketplace add sendbird/sendbird-plugins
claude plugin install sendbird-client@sendbird
claude plugin install sendbird-cli@sendbird
```

Open this sample's folder in a new session and run `/sendbird-cli:sendbird-setup` to sign in and choose your app. Then ask for a feature, for example "set up push notifications".

In Codex:

```bash
codex plugin marketplace add sendbird/sendbird-plugins
codex plugin add sendbird-client@sendbird
codex plugin add sendbird-cli@sendbird
```

Start a new session. When Codex shows **Hooks need review**, choose **Review hooks**, check what each hook runs, and press `t` to trust them. Then call `$sendbird-cli:sendbird-setup` in this sample's folder to sign in and choose your app, and ask for a feature, for example "set up push notifications".

The Client Plugin runs local shell scripts as hooks. Review [What runs on your machine](https://github.com/sendbird/sendbird-client-plugin#what-runs-on-your-machine) before installing.

## Troubleshooting

1. General
   - After each of these you might want to rebuild the project and run\*
   - You can run `yarn clean` from root directory, this might help to solve some issues and clean old builds
   - Sometimes it is advised to delete yarn.lock, but we do not recommend it for compatibility issues, do it at your own risk
   - Make sure you have prerequisite software installed before your run this app, they can be found here: https://reactnative.dev/docs/environment-setup
   - Sometimes deleting node_modules folder and reinstalling the dependencies again helps
2. iOS
   - Clean the build Cmd+Shift+K, also just rebuilding without cleaning the build can work sometimes
   - Do `pod update` and then `pod install` in the ios/ folder
   - Delete the ios/build folder
   - It is better not to change any build phases, rules, settings in XCode, as it may cause further issues
   - It is better to not update packages in package.json, or ios/Pods, or Android packages versions
     - Or do it very carefully
   - If you have an issue/error try to Google that and follow the instructions
3. Android
   - If you run on real device, check if everything installed and especially Android studio
   - Check if your device is visible by `adb devices`, sometimes it may not work or have lags. In this case call: `adb kill-server` and `adb start-server`
   - You might build the project using `npx react-native run-android`, but if it fails you might need to run it with Android studio
   - If you can't load bundle from 8081 port, run `adb reverse tcp:8081 tcp:8081` and restart app.
