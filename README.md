# BreathShape — Privacy Policy

**Last updated: December 30, 2026**

> Also available as a formatted page: <https://breathshape.github.io/privacy/>, and at its first address, <https://ardahandogru.github.io/breathshape-privacy/>, which the stores and the app link to.
>
> `index.html` is the published page and `privacy-policy.html` is an identical copy. Keep all three files in step. The page at breathshape.github.io/privacy/ is a copy of `index.html`, taken from here every day by that site's `sync-privacy.yml`: never edit it there.

BreathShape is a breathing app made by Yardang ("we", "us", "our"). This policy explains what the app sends off your phone, who receives it and why, and what stays on your phone.

## The short version

- There's no account to create. We never ask for your name, email, or phone number.
- Your session history, custom patterns, and settings stay on your phone.
- The app sends anonymous usage events to PostHog, and purchase records to RevenueCat, which passes them on to PostHog.
- Breath Detect uses the microphone on your phone only. The audio is never sent anywhere.
- No ads in the app, no advertising ID, no tracking across other apps or websites, and we never sell data.

## What the app sends, and why

### Usage analytics (PostHog)

To learn which features people use and where the app can improve, BreathShape sends short usage events to PostHog:

- The app being opened, closed, installed, or updated
- A breathing pattern being chosen, with the pattern's name. For patterns you create, the app sends only the word "Custom", never the name you gave it.
- A session starting, with the pattern's name, its shape, and the length of one breathing cycle
- A session ending, with how many seconds you practiced, whether you finished at least one cycle, and whether the session was saved to your history. From version 1.4.5, a session you leave also says where in it you were: before pressing play, in the countdown, playing or paused. Also from version 1.4.5, the app sends an event when it asks the App Store or Google Play to show its rating window; the app doesn't learn whether the window appeared or what you did with it.
- The upgrade screen being opened, with which button opened it and which set of prices it showed; which plan you tap there (yearly or lifetime, and in earlier versions monthly); its buy button being tapped, and whether the store's purchase window was then closed without buying or failed, with the store's error code; if you closed that window without buying, the reason you pick if you answer when the app asks, once, what stopped you (from a short list; you can close the question without answering); and the upgrade screen being closed or used to buy or restore Pro, with the plan bought

Each event also carries basic device information: the device's make and model, its operating system (Android or iOS) and version, app version, language, time zone, screen size, network type (Wi-Fi or mobile data), and, on Android, the mobile carrier name. Events are tied to a random ID that the app creates when it is installed. That ID is not linked to your name, email, Google or Apple account, or advertising ID, and reinstalling the app creates a new one. We don't record your screen.

### Purchases (RevenueCat, the App Store and Google Play)

When you buy BreathShape Pro, the App Store (on iPhone and iPad) or Google Play (on Android) handles the payment. We never see your card or payment details. RevenueCat checks your purchase with the store so the app can unlock Pro and restore it on a new device. RevenueCat receives what you bought and when, your subscription's status and renewal dates, your store's country and currency, basic device information, and a random ID the app creates for this purpose. We also use these records to see how many people buy Pro. RevenueCat passes them on to PostHog (a purchase, a free trial starting, ending or becoming a paid subscription, a renewal, a cancellation, and the price), tied to the random ID of the app's usage events rather than to you, so we can see which parts of the app lead people to Pro and how many free trials become subscriptions.

On iPhone and iPad, the app also gives RevenueCat a one-time code from Apple, which RevenueCat uses to ask Apple whether you installed BreathShape after tapping one of our ads in the App Store. If you did, Apple says which ad campaign, ad group, and search keyword it was, and we use that to see whether our ads lead to people buying Pro. Apple's answer doesn't include your name, your Apple account, or an advertising ID, and it isn't used to follow you across other apps or websites.

### The BreathShape website

When you tap a store button on breathshape.github.io, or a link of ours there sends you on to your store, the site sends one event to PostHog: which page it was, which store, the name of the link's campaign (such as the page or the pin it came from), the site's address, and the time. PostHog works out your country from your IP address, adds it to the event, and then discards the IP address without storing it. The site sets no cookies, stores nothing in your browser for this, and doesn't record who you are: PostHog needs an ID on every event, so each tap gets a new random one that isn't used again. It isn't connected to the app or to the app's random ID. We use this to see which pages lead people to the app. GitHub hosts the site and, like most web hosts, logs visitors' IP addresses for security. We don't have access to those logs.

### Your IP address and location

Like any internet connection, PostHog and RevenueCat see your device's IP address when the app contacts them. We've set PostHog not to store it and, for the app, not to use it to estimate your location. For a tap on a store button on our website, PostHog uses it once to work out the country, as described above. RevenueCat doesn't use it to collect your location either. The app never asks for your location.

## Microphone (Breath Detect)

Breath Detect is optional and off until you turn it on, and your device asks for your permission before the app can use the microphone. While Breath Detect is on, the app measures how loud your breathing is to tell when you breathe in and out. To do that, it writes the sound to a temporary file in the app's private storage on your phone, and deletes the file when Breath Detect stops. The audio is never sent anywhere, and no one listens to it. You can turn Breath Detect off at any time, or remove the microphone permission in your phone's settings.

## What stays on your phone

Your session history, totals and streak, your plan and the answers behind it (all but the one named above), custom patterns (including their names), and settings are stored only on your phone. They are never sent to us or to anyone else. The usage events described above are sent separately and contain only what is listed there.

## What we don't collect

We don't collect your name, email address, phone number, contacts, photos, files, or location, and we don't use your advertising ID. BreathShape has no ads and doesn't track you across other apps or websites.

## Who receives data

Only the services that run the app for us. They handle the data on our behalf and under their own privacy policies:

- **PostHog**, for usage analytics, on servers in the United States. [PostHog Privacy Policy](https://posthog.com/privacy)
- **RevenueCat**, for purchases and subscriptions. [RevenueCat Privacy Policy](https://www.revenuecat.com/privacy)
- **Apple**, for payments on iPhone and iPad. [Apple Privacy Policy](https://www.apple.com/legal/privacy/)
- **Google Play**, for payments on Android. [Google Privacy Policy](https://policies.google.com/privacy)

We don't sell your data, and we don't share it with advertisers, data brokers, or anyone else.

## How long data is kept

PostHog deletes usage events after one year. RevenueCat keeps purchase records for as long as they're needed to keep Pro working on your devices and for our accounting. Data on your phone stays there until you delete it.

## Security

Everything the app sends to PostHog and RevenueCat is encrypted in transit over HTTPS.

## Your choices

- Delete a single session in History by swiping it left, or delete your whole history from the menu in History.
- Uninstalling the app removes everything stored on your phone. On Android, clearing the app's storage in your phone's settings does the same.
- Usage events and purchase records are tied only to random IDs, not to who you are, so we can't look them up by your name or email. If you have a question about them, email us.

## Children

BreathShape is meant for adults and is not directed at children under 13. We don't knowingly collect information from children.

## Changes to this policy

When the app's data practices change, we'll update this page and the date at the top.

## Contact

Questions about this policy or the app's data practices: <yardangdev@gmail.com>

---

© 2026 Yardang. All rights reserved.
