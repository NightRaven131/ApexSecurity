# Apex Security

Android personal evidence-capture application. Kotlin, Jetpack Compose, Material 3, CameraX, Android foreground services, local GPS_PROVIDER location, and offline sherpa-onnx inference.

> **Operational safety:** Apex Security is designed for the owner's own device. When armed, Android displays a persistent foreground-service notification and its camera/microphone privacy indicators remain under Android control. This application does not hide capture, bypass permission prompts, or upload evidence to a remote server.

## Project status

This ZIP is a source project, not a tested APK. The app has real Android service, media, storage, location, logging, and offline-inference code, but it requires compatible ONNX model files and device-level verification before the system can be armed. No claim is made that dual-camera capture or audio inference will work on every handset.

| Area | Implementation in this source | Important qualification |
|---|---|---|
| Architecture | MVVM presentation state (`ApexViewModel`/StateFlow), domain models, local repositories, capture services, Compose UI | Service owns capture lifecycle; repositories own local persistence and model loading. |
| Voice command | Offline multilingual Whisper ASR + speaker-embedding similarity; exact whole-utterance `hah` / `Apex` matching | No cloud STT. It is not a dedicated low-power wake-word KWS model; false acceptance/rejection remains possible. |
| Owner enrollment | Imports both MP3 enrollment files; decodes them locally and averages speaker embeddings; additional calibration MP3s can be imported | Use several clean samples. Similarity is not biometric-grade identity proof. |
| Speaker diarization | sherpa-onnx pyannote segmentation, segment transcription, per-segment embedding, persistent `Victim A`–`Victim Z` clustering; merge and split controls | Runs over short buffered windows, not streaming frame-by-frame. Overlapping speech, noise and short utterances can produce `Unknown` or incorrect clusters. |
| Audio evidence | Android `AudioRecord` + Android `MediaCodec` AAC-LC encoder; mono, 64 kbps, 16 kHz; 15-minute M4A segments | Native Android does not provide a general MP3 encoder. Output is valid `.m4a`/AAC, **not MP3**. The extension is never falsified. |
| Cameras | CameraX concurrent front/rear VideoCapture + ImageCapture; 10-minute video segments; periodic JPEG photos | Concurrent availability and the particular video+photo use-case combination are hardware-dependent. When dual mode fails, rear-only fallback is reported. |
| Video preset | CameraX SD (480p-class) or HD (720p-class), with a lower-quality fallback | CameraX does not expose a portable fixed 15 FPS/bitrate guarantee through `Recorder`; the encoder and sensor decide actual FPS/bitrate. |
| Photos | JPEG quality request 78; CameraX resolution preference 1280×720 with supported fallback | The handset may choose a different stream resolution, aspect ratio or fallback. |
| Location | Android `LocationManager` using local GPS_PROVIDER, configurable 5–60 s interval (default 7 s) | Requires a GNSS/GPS fix and location permission; indoors or when GPS is disabled, no fix may arrive. |
| Device logs | NotificationListenerService, UsageStatsManager, battery, screen/user-present, charger, network, time, package events | Notification text and app usage require special access. Android sandbox prevents general reading of other apps' internal content or keystrokes. |
| Storage | Numbered `Rec001`…`Rec999`, then `Rec1000`+, incremental JSONL and text logs, read-back integrity check, ZIP export | Public `/storage/emulated/0/ApexSecurity` needs All files access on Android 11+. Otherwise it uses app-scoped external storage. |
| Recovery | Persistent FGS notification; service uses `START_NOT_STICKY`; boot receiver records recovery-needed state | It never silently restarts camera/microphone after boot or process death. A force-stop requires the user to launch the app again. |

## Requirements

- Android 10 / API 29 or newer; compile/target SDK 36.
- Java 17 for build.
- Android Studio with Android SDK Platform 36 and Build Tools 36.0.0, or the included `gradlew` bootstrap script on a machine with internet access.
- A device with a working microphone and at least one camera. Concurrent front/rear capture requires explicit support from the phone's camera implementation.
- ONNX models installed by the user (see below). They are intentionally not bundled in this source ZIP.

## Build locally

```bash
chmod +x gradlew
./gradlew clean test assembleDebug
```

APK output:

```text
app/build/outputs/apk/debug/app-debug.apk
```

The launcher script pins Gradle 8.13 and bootstraps that distribution from `services.gradle.org` if it is not already cached. The standard wrapper JAR is not included because it could not be fetched in this environment; the script is a self-contained Gradle bootstrap launcher. CI uses the same launcher.

## Install offline voice models

Open **Voice** in the app and import each file into its named slot. Import files from a trusted sherpa-onnx model release and verify the license for each model separately.

1. **Whisper multilingual encoder** → `asr-encoder.onnx`
2. **Whisper multilingual decoder** → `asr-decoder.onnx`
3. **Matching Whisper `tokens.txt`** → `asr-tokens.txt`
4. **16 kHz speaker-recognition embedding ONNX** → `speaker-embedding.onnx`
5. **Pyannote speaker-segmentation ONNX** compatible with sherpa-onnx `OfflineSpeakerDiarization` → `speaker-segmentation.onnx`

Model sources:

- [sherpa-onnx pretrained model catalogue](https://k2-fsa.github.io/sherpa/onnx/pretrained_models/index.html)
- [sherpa-onnx speaker recognition model releases](https://github.com/k2-fsa/sherpa-onnx/releases/tag/speaker-recongition-models)
- [sherpa-onnx speaker segmentation model releases](https://github.com/k2-fsa/sherpa-onnx/releases/tag/speaker-segmentation-models)
- [sherpa-onnx speaker diarization documentation](https://k2-fsa.github.io/sherpa/onnx/speaker-diarization/index.html)

Use one matching Whisper model family/version for encoder, decoder and tokens. For diarization, choose a pyannote segmentation model specifically supported by the sherpa-onnx version in the dependency. The app validates presence and native model construction, but importing an arbitrary ONNX file does not prove that it has the expected tensor names, dimensions or architecture; an incompatible model will fail when the inference engine initializes.

The Kotlin sherpa-onnx API is Apache-2.0 upstream. The Gradle AAR currently comes from a third-party Maven packaging repository (`com.xdcobra.sherpa:sherpa-onnx:1.13.8-1`), not the upstream project’s own Maven Central publication. Review that package and its native binaries before distributing. Model files can carry separate licenses and attribution requirements; check them individually.

## Owner voice enrollment

1. Import `Voice Enrollment - Hah.mp3`.
2. Import `Voice Enrollment - Apex.mp3`.
3. Build the owner profile. Both command samples are required for the initial profile.
4. Import additional clean calibration MP3s to improve the averaged speaker embedding.
5. Use the 4-second voice test in a quiet environment and tune the similarity threshold.

A single sample is weak evidence of speaker identity. The threshold is a cosine-similarity threshold, not a calibrated probability. Different microphones, distance, emotion, background noise and illness can change embeddings. A matching score never proves who a person is.

While **ARMED**, a single `AudioRecord` stream is processed locally in RAM. An eight-second rolling sample buffer is overwritten as new audio arrives; no pre-activation audio file is created. Whisper transcribes short windows to detect the exact single-word command, and the speaker embedding must also cross the owner's threshold. Text such as “I said hah” is rejected because the recognized utterance must normalize to the one word only. This reduces casual false triggers but cannot eliminate them.

## Permissions and first run

1. Launch the app and grant camera, microphone, location and notification runtime permissions.
2. Import the ONNX files and both owner voice MP3s, then build the profile.
3. Optionally enable **Notification access** to capture notification metadata/text and **Usage access** to record foreground app events.
4. Enable **All files access** to use `/storage/emulated/0/ApexSecurity`. If not granted, the app selects its app-scoped external directory; the dashboard displays the actual path.
5. Keep the app visible and press **ARM SYSTEM**. Android 14+ restricts camera/microphone/location foreground-service starts from the background; Apex Security starts the service only from the visible UI after permission checks.
6. Say `hah` to enter **EVIDENCE ACTIVE**. Say `Apex` or use the notification/manual stop action to end the session.

All evidence processing and storage are local. The manifest intentionally does not request `INTERNET`. Export is user-initiated via Android Sharesheet.

## Evidence folder layout

```text
ApexSecurity/
├── Rec001/
│   ├── Rec001.txt
│   ├── audio/audio_001.m4a
│   ├── video/front_001.mp4
│   ├── video/rear_001.mp4
│   ├── photos/front/*.jpg
│   ├── photos/rear/*.jpg
│   ├── location.jsonl
│   ├── events.jsonl
│   ├── metadata.json
│   └── integrity.json
└── Rec002/ ...
```

`events.jsonl` and `location.jsonl` are appendable JSON Lines files so records can be flushed incrementally; `location.jsonl` is intentionally used instead of rewriting one large `location.json`. On session close, event records are normalized into timestamp order and `RecXXX.txt` is regenerated. `integrity.json` records whether each file passed a read-back check; it is not a cryptographic signature and does not prove that a media container can be decoded on every player.

Session folders are never overwritten. After `Rec999`, numbering continues with `Rec1000`, `Rec1001`, and so on. No automatic retention/deletion policy is implemented.

## GitHub Release build flow

The workflow is `.github/workflows/build-apk.yml` and only runs with `workflow_dispatch`.

1. Put `ApexSecurity-Source.zip` on a GitHub Release in the repository.
2. Open **Actions → Build Apex Security APK → Run workflow**.
3. Enter that release's `release_tag`; keep `source_asset` as `ApexSecurity-Source.zip` unless the asset has another name.
4. The workflow downloads the ZIP from that GitHub Release with the repository-scoped `GITHUB_TOKEN`. It does not build the checked-out branch source.
5. It extracts the ZIP, finds the one Gradle root, installs Java 17 and Android SDK 36, runs `clean test assembleDebug`, verifies the APK, prints SHA-256 and uploads the APK as an Actions artifact.

No personal access token, signing key or secret is embedded. This workflow produces a debug APK; a production release needs an explicit signing configuration supplied through GitHub Secrets and is deliberately not fabricated here.

## Tests and physical-device validation

`app/src/test` contains JVM tests for session numbering, exact command parsing and the rolling audio window. Run them with `./gradlew test`.

Before relying on evidence capture, test on the exact handset and Android build:

- Import all five matching ONNX files; initialize the engine and run repeated owner/non-owner voice tests in quiet and noisy conditions.
- Verify `hah` activation and `Apex` stopping; include normal conversation containing those syllables and test both speakers.
- Confirm armed mode creates no audio files and active mode creates playable `.m4a` audio segments.
- Verify audio stop flushes the final AAC encoder segment and inspect playback/continuity.
- Test both cameras with concurrent capability; inspect actual front/rear output. Test the expected rear-only fallback on a handset that cannot bind concurrent use cases.
- Check that photo timestamps follow the configured interval and actual resolution matches the device's negotiated stream.
- Lock the phone, switch apps, screen off, and observe whether the FGS continues. Check vendor battery controls and thermal throttling.
- Verify location accuracy, update interval and behaviour indoors/outdoors.
- Enable Notification access and Usage access; verify only available metadata/app-transition events are captured.
- Fill storage, revoke permissions mid-session, disconnect the charger/network, rotate time zones and kill the process in a controlled test. Verify status/error logs and session numbering.
- Open all videos, photos, audio and exported ZIP in external applications. Read-back validation alone is not an end-to-end media decoder test.

No physical handset tests or APK build were possible in the authoring environment for this ZIP. See [Android limitations](docs/ANDROID_LIMITATIONS.md) and [test matrix](docs/TESTING.md).
