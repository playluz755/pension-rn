# Proof-of-life check (React Native, TypeScript)

Confirms a pensioner is alive and present for a periodic review. Written in TypeScript, targeting React Native.

The recipient does a short liveness capture, and a pass refreshes the payment schedule.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Setup

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Worth knowing

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

## Related

See https://github.com/faceonlive/idv-agent for a ready-made identity-verification agent when a single use case isn't enough.

Only tested on the hardware I had around, so your mileage may vary.
