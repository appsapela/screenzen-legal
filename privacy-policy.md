# Pausewise Privacy Policy

_Last updated: 6 December 2026 (app updates added; the app is now called Pausewise, formerly ScreenZen)_

Pausewise is a digital wellbeing app that helps you understand and limit your screen time. This policy explains what information Pausewise uses and what it does with it.

**Short version: your app names and screen time stay on your phone.** Pausewise has no account system and no servers of its own. If you allow it, Pausewise sends anonymous usage statistics and crash reports to the services named below. The free version shows a few ads from Google. Neither the statistics, the crash reports nor the ads are ever given your apps, your screen time or anything you typed. Pausewise does not sell your data for money.

## What Pausewise uses

### App usage information (Android: Usage Access)
With your permission, Pausewise reads which apps you open, when, and for how long. Pausewise uses this only to:

- show your screen time, most used apps and trends;
- apply the daily limits, Mindful Pauses, schedules and focus sessions that you set.

This information is processed and stored only on your device. It is never part of usage statistics or crash reports.

### List of installed apps
Pausewise reads the names and icons of apps that appear in your launcher so that you can choose which apps to limit. This list stays on your device.

### Screen Time (iPhone)
On iPhone, Pausewise uses Apple's Screen Time framework. Apple does not give Pausewise the names of the apps you choose or your raw usage. Usage reports are drawn by Apple inside a protected view, and the data never reaches Pausewise's code or leaves your device.

### Your settings
Your limits, schedules, daily goal, focus history, streaks and the optional name you enter are saved in the app's local storage on your device.

## Permissions (Android)

| Permission | Why Pausewise needs it |
|---|---|
| Usage access | To measure screen time and know which app is open, so limits can work. |
| Display over other apps | To show the Mindful Pause, Time's Up and focus screens over an app you limited. |
| Foreground service | To keep your limits running in the background while you use other apps. |
| Notifications | To show the ongoing "Pausewise is on" notification while limits are active. |
| Run at startup | To turn your limits back on after the phone restarts. |
| Internet and network state | To handle purchases, to load ads in the free version, to check for app updates, and to send usage statistics and crash reports if you allow them. |
| Wake lock | Used by the focus alarm and by Google's ads library. |
| Media playback service | To keep the optional focus sound playing while your screen is off. |

You can withdraw any permission at any time in Android Settings. The focus timer keeps working, but screen time and limits will stop.

## Purchases (Pausewise Pro)

Payments are taken by Apple (App Store) or Google (Google Play). Pausewise never sees your card or bank details.

To unlock, check and restore Pro, Pausewise uses RevenueCat (https://www.revenuecat.com/privacy). RevenueCat receives what you bought and when, the store's record of the purchase, a random identifier for this install, your phone model, system version, app version, language, currency and country. It is not given your name, email address, app names or screen time, and it is not used for advertising.

This is needed to provide what you buy, so the switches for usage statistics and crash reports do not turn it off. Where the law asks for a legal basis, it is the contract with you.

## Ads (free version)

The free version shows ads from Google AdMob. Pausewise Pro has no ads.

- **Where:** at the end of the Insights screen, a small banner at the end of the Me screen, and a rewarded ad that you can choose to watch to unlock one extra focus sound or one extra app limit for 24 hours. There are no ads in a new user's first 3 days, during a focus session, on the pause, time's-up or block screens, during setup, on the purchase screen, over other apps or in notifications.
- **Not personalised:** Pausewise asks only for non-personalised ads, does not use the advertising identifier on Android, and does not ask to track you on iPhone. Ads are limited to Google's "G" (general audiences) rating.
- **What Google receives:** your internet address (from which it can work out an approximate location), details of your phone, system and app, identifiers for the app or install (such as Android's app set ID or the identifier Apple gives an app's developer), which ads you saw and how you used them, and diagnostics such as crashes and performance of the ads library. Google uses this to show and measure ads, to prevent fraud and to improve its service. It is never given your app names, screen time, limits or anything you typed.
- **Your choice:** in the European Economic Area, the United Kingdom and Switzerland, Google's consent form asks you before ads are loaded. You can change your answer in **Me > Privacy and data > Ad privacy choices**. The switches for usage statistics and crash reports do not turn ads off.

How Google uses this data: https://policies.google.com/technologies/partner-sites and https://policies.google.com/privacy.

## App updates

When Pausewise starts, it can ask Expo's update service (u.expo.dev) whether a newer version of the app's code is available. The request contains a random identifier generated on your phone for this install (not linked to your name, account or any hardware identifier), the app's runtime and update IDs, the platform (Android or iOS) and the update channel. If the last start of an update failed, it also contains the IDs of the failed updates and the text of the error that stopped the app from starting. As with any internet request, your internet address is visible to that server. It does not contain your app names, screen time, settings or anything you typed. Expo keeps the identifier and internet address with each request; the error text is kept in raw logs for three days. Expo does not use this for advertising. Expo's privacy policy: https://expo.dev/privacy. This is needed to deliver fixes, so the switches for usage statistics and crash reports do not turn it off. Updates only change the app's code and text; they never ask for new permissions.

## Usage statistics and crash reports

| Service | What it is for | Their privacy policy |
|---|---|---|
| PostHog | Which Pausewise features are used | https://posthog.com/privacy |
| Google Analytics for Firebase | Which Pausewise features are used, and where installs come from | https://firebase.google.com/support/privacy |
| Sentry | Crashes and errors | https://sentry.io/privacy/ |

### What is sent
- **Usage statistics:** events from a fixed list, such as "app opened", "onboarding step seen", "permission turned on", "limit created", "focus session finished", "Pro screen seen" or "purchase completed", with a few fixed details such as the kind of limit (daily limit or pause), the focus mode or the plan (monthly, yearly or lifetime).
- **Crash reports:** the error, the place in Pausewise's code where it happened, and the phone's state needed to understand it, such as battery, free memory and storage, network type and which permissions Pausewise has been given. Package names and the names you or your phone use for apps are removed from error messages before they are sent.
- **With both:** phone model, system version, Pausewise version, language, time zone, rough location (country or city, worked out from your internet address) and a random identifier for this install.

Google Analytics also records some events of its own, such as first open, session start and app update.

### What is never sent
Names or package names of your apps, screen time or usage minutes, which apps you limit, tag, group, preset or schedule names, your name, your PIN, and what is on your screen. Pausewise does not record your screen, does not use the advertising identifier and does not ask to track you across other apps or websites.

### Your choice
- In the European Union, the rest of the European Economic Area, the United Kingdom and Switzerland, nothing is sent until you agree.
- Elsewhere, sharing is on until you turn it off. Pausewise tells you this when you first open it.
- You can turn usage statistics and crash reports on or off separately at any time in **Me > Privacy and data**. Turning statistics off also discards the random identifier used for them.

Where the law asks for a legal basis, we rely on your consent in the regions above and on our interest in keeping the app working and improving it elsewhere. PostHog and Sentry data is stored in the United States, as is RevenueCat's. Google may process data there and in other countries.

## What Pausewise does not do

- Pausewise does not show personalised ads and does not sell your data for money.
- Pausewise Pro shows no ads.
- Pausewise does not read the content of other apps, your messages, photos or what you type in other apps.

## Deleting your data

The data on your phone is deleted when you uninstall Pausewise. You can also clear it in Android Settings > Apps > Pausewise > Storage > Clear storage. Statistics and crash reports already sent are not linked to your name; they are deleted after the service's retention period. Purchase records are kept as long as needed to provide Pro and to meet accounting rules. To ask for earlier deletion, write to the address below.

## Children

Pausewise is not directed at children under 13 and does not knowingly collect information from them.

## Changes

If this policy changes, the new version will be published at this address with a new "Last updated" date.

## Contact

Questions about this policy: **appsapela@gmail.com**
