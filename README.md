# Offline queue and sync for the barrier kiosk

![Kotlin](https://img.shields.io/badge/Kotlin-1.9-7F52FF) ![license](https://img.shields.io/badge/license-MIT-green)

Works with no signal at the barrier kiosk and syncs decision results to your server whenever a connection appears. Residents confirm themselves at a barrier kiosk when plate reading alone is not enough.

> Usable as a starting point; not hardened for production.

## Features

- Works fully offline
- SQLite outbox of results
- WorkManager retry with exponential backoff
- Rows deleted only after a 2xx

## Quick start

- **SDK:** Download the Android SDK from the FaceOnLive repo (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and copy the aar files into `app/libs/`.
- **Licence:** You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`.
- **Build:** Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync.
- **Device:** Deploy to a phone, not an emulator.
- **Try it:** Identify a photo with airplane mode on, then turn it off and watch the queue drain.

## Configuration

| Setting | Value | What it does |
|---|---|---|
| `Policy.MATCH` | 0.82 | similarity needed to count as the same resident |
| `Policy.LIVENESS` | 0.55 | liveness score needed before a match is even tried |
| `Policy.COOLDOWN_SEC` | 10 | seconds before the same resident can trigger again |
| `Policy.MAX_FAILS` | 3 | failed tries before it hands over to a person |

Tune these on photos from your own devices before trusting them.

## Project layout

- `App.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `Outbox.kt`
- `Policy.kt`
- `SyncWorker.kt`
- `Ui.kt`

## Roadmap

- [x] Works fully offline
- [ ] Signed payloads
- [ ] Per-row retry counter and dead-letter state
- [ ] Sync status screen
- [ ] Batch posting

## Related

Uses the FaceOnLive Android SDK for detection, templates, liveness and the on-device gallery. SDK repo: https://github.com/FaceOnLive/Face-Recognition-SDK-Android

When you outgrow a single on-device check, [idv-agent](https://github.com/faceonlive/idv-agent) is the FaceOnLive reference for the complete identity-verification flow.

## License

MIT. See `LICENSE`.
