# New-hire onboarding: 1:1 verify

Compares a live capture with one reference photo for the hire and says pass or fail, with the reason.

```
1. aar files -> app/libs/
2. face.license=... in local.properties
3. open in Android Studio, run on an arm64 phone
```

Pick a reference photo and a live photo; the result shows up under the buttons.

Face matching and liveness come from the FaceOnLive Android SDK, so the images never leave the phone: [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android).
For the server-side version of this whole flow, see https://github.com/faceonlive/idv-agent.

MIT.
