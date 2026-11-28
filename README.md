# Little Ideas

A small installable notes app designed for iPad and Android phones.

## What works in this first version

- Create, edit, search, star, and delete ideas.
- Notes are stored in the browser on the current device and remain available offline after the app has loaded once.
- The layout adapts to phone and tablet screens.
- The app can be installed from a browser when served from a secure website.
- An AI writing panel is included, but it needs an online AI service connection before it can generate drafts. No AI key is stored in this app.

## To use on both devices

Publish this folder to a secure website (HTTPS), then open that address in Safari on iPad and Chrome on Android and choose **Add to Home Screen** or **Install app**. Each device currently keeps its own local notes; syncing notes between devices requires adding a shared account and sync service.

## Next pieces to finish

1. Connect the AI writing panel to a protected server endpoint so AI credentials are never exposed in the app.
2. Add account sign-in and encrypted cloud sync so the same ideas appear on both devices.
3. Publish the app over HTTPS for installation and offline caching.

- Dictate with the app mic button in browsers that support speech recognition; on iPad Safari, use the microphone on the on-screen keyboard.
