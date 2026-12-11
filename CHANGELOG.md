# Changelog

All notable changes to @zapiack/react-native are listed here. Versions follow [semantic versioning](https://semver.org).

## 0.3.2

- Needs Zapiack for Android 0.3.2, which stops laid-out notifications being cut off while collapsed.

## 0.3.1

- Needs Zapiack for Android 0.3.1, which fixes extra text lines not showing and makes laid-out notifications fit the screen.

## 0.3.0

- Needs Zapiack for Android 0.3.0. Urgent pushes drop down from the top on Android.
- Laid-out designs: extra text with its own style, shaped pictures, up to six buttons with icons (your own too, on Android), round and raised buttons.

## 0.2.1

- Fixed: a `ZapiackCall` or `ZapiackRealtime` built without a `url` never connected. An option passed as `undefined` replaced the default address, so every attempt failed quietly and was retried. Options left undefined now keep their defaults.
- Voice & Video is in pilot beta. An account needs access before it can create a room, start a call or mint a call token; until then those requests fail with HTTP 403 and the error code `calls_pilot_access_required`. Request access in the Zapiack dashboard under Voice & Video.

## 0.2.0

- Realtime: `ZapiackRealtime` for live messages over one WebSocket (pure JavaScript): channels, presence, signals, resume after a dropped connection.
- Calls: `ZapiackCall` from `@zapiack/react-native/calls`, voice and video for one-to-one and group calls over the same connection, with camera switching, speaker routing and recovery when the phone changes network. Needs `react-native-webrtc` and `mediasoup-client`.

## 0.1.0

First release.

Push for React Native on iOS and Android, as a thin bridge over the native libraries.
