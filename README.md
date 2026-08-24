# Daily Devotion — React Native App

A mobile devotional application built with React Native and TypeScript. It retrieves daily devotional content from a remote endpoint, presents verse details, supports personal notes and archived entries, and plays devotion audio.

## Implemented features

- Daily devotional content fetched from an API
- Verse and devotional detail screens
- Audio playback with React Native Track Player
- Archive browsing
- Personal note creation
- Native-stack navigation
- Local persistence through AsyncStorage
- Responsive mobile sizing and reusable screen styles

## Stack

- React Native 0.68
- React and TypeScript
- React Navigation
- React Native Track Player / React Native Sound
- AsyncStorage

## Run locally

Install dependencies and start Metro:

```bash
npm install
npm start
```

Then run a platform build:

```bash
npm run android
# or
npm run ios
```

Android development requires Android Studio and a configured emulator or device. iOS builds require Xcode on macOS.

## Author

[Joshua Shalim](https://github.com/JoshuaShalim) — Full-Stack and React Native Developer in Doha, Qatar
