# Parcel locker (Android, Kotlin)

Asks a recipient for a face check only when a risk rule fires, so most sessions are never interrupted.

## If it doesn't work

| Symptom | Likely cause |
|---|---|
| "no licence" in logcat | `face.license` is missing from `local.properties` |
| Build cannot find the SDK classes | the aar is not in `app/libs/` |
| Everything is rejected as not live | testing on an emulator or a photo of a screen; use a real phone and a real face |
| Slow or frozen UI | an engine call is running on the main thread; use `FaceEngine.worker` |
| Right person keeps failing | lighting, or an enrolment photo that is old or blurry. Lockers are outdoors, so glare and rain decide your accuracy. Keep a PIN fallback for those days. |

## Setup

- [ ] Download the Android SDK from the FaceOnLive repo (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and copy the aar files into `app/libs/`.
- [ ] You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`.
- [ ] Sync Gradle in Android Studio (JDK 17).
- [ ] Use a physical device; liveness needs a real camera.
- [ ] Press the two buttons: a small action clears at once, the big one from a new device asks for a face check.

## Notes

Face matching and liveness come from the FaceOnLive Android SDK, so the images never leave the phone: [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android).

Need the document step as well? See [idv-agent](https://github.com/faceonlive/idv-agent), an identity-verification agent from FaceOnLive that runs document, liveness and face match as one flow.
