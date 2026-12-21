<div align="center">

# RecordWav

**A lightweight Android WAV / PCM audio recording library**

Record · Pause & Resume · Skip Silence · Real-time Audio Callbacks · Playback · Parsing — all in one API

[![API](https://img.shields.io/badge/API-21%2B-brightgreen.svg?style=flat-square)](https://android-arsenal.com/api?level=21)
[![JitPack](https://jitpack.io/v/shaoshuai904/RecordWav.svg)](https://jitpack.io/#shaoshuai904/RecordWav)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84.svg?style=flat-square&logo=android&logoColor=white)](#)
[![GitHub Stars](https://img.shields.io/github/stars/shaoshuai904/RecordWav.svg?style=flat-square&logo=github)](https://github.com/shaoshuai904/RecordWav/stargazers)

[简体中文](README.md) | English

[📱 Download Demo APK](screens/app_v1.2.3.apk?raw=true) · [🚀 Quick Start](#-quick-start) · [📖 Usage](#-usage) · [🧩 API Reference](#-api-reference)

</div>

---

## ✨ Why RecordWav

| Feature | Description |
| --- | --- |
| 🎙️ **Full recording control** | `startRecording()` / `pauseRecording()` / `resumeRecording()` / `stopRecording()` — pause and resume seamlessly within the same file |
| 🤫 **Skip silence** | Built-in `PullTransport.Noise` mode automatically drops silent fragments below the amplitude threshold and keeps only the voiced parts, producing much more compact recordings. Tolerable silence duration and silence-report threshold are configurable |
| 📊 **Real-time audio callbacks** | Every audio chunk is delivered on the main thread. Use `maxAmplitude()` for volume/dB metering, or `toBytes()` / `toShorts()` for raw PCM data — perfect for waveform animations, volume bars or streaming speech recognition |
| 🎧 **Playback** | Ready-to-use `PlayDialog` (play/pause, progress bar, duration display) and UI-less `PlayUtils` playback control, plus support for the system player |
| 🔍 **WAV parsing** | `WaveFileReader` reads standard WAV files: sample rate, channels, bits per sample, sample count, and full PCM samples split by channel |
| ⚙️ **Flexible configuration** | Audio source, sample rate (44100 / 22050 / 16000 / 11025 Hz, etc.), mono/stereo and 8/16-bit depth are all configurable; buffer size is calculated automatically |
| 🪶 **Lightweight, zero third-party deps** | The core library depends only on `androidx.annotation`, supports `minSdk 21`, compiles/targets SDK 35, and integrates with a single line of dependency |
| 🧑‍💻 **Kotlin & Java demos** | The demo app ships with complete UI implementations in both Kotlin and Java — just copy and use |

> **Typical use cases**: voice notes, meeting minutes, interviews, speech-recognition capture, volume/waveform visualization, audio teaching demos, and more.

## 📸 Screenshots

<p align="center">
  <img src="screens/show_recorder.png" width="90%" alt="RecordWav demo: start, pause, resume and stop recording" />
</p>
<p align="center"><sub>Demo walkthrough: start · pause · resume · stop, with silence skipping and audio config</sub></p>

## 📦 Quick Start

**Requirements**

- Android 5.0 (API 21) or higher
- AndroidX enabled (`android.useAndroidX=true`)
- `RECORD_AUDIO` permission (request at runtime on Android 6.0+)

### 1. Add the JitPack repository

**`settings.gradle` (recommended for Gradle 7+)**

```groovy
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url 'https://jitpack.io' }
    }
}
```

<details>
<summary>Older Gradle: configure in root <code>build.gradle</code></summary>

```groovy
allprojects {
    repositories {
        google()
        mavenCentral()
        maven { url 'https://jitpack.io' }
    }
}
```

</details>

### 2. Add the dependency

[![JitPack](https://jitpack.io/v/shaoshuai904/RecordWav.svg)](https://jitpack.io/#shaoshuai904/RecordWav)

```groovy
dependencies {
    implementation 'com.github.shaoshuai904:RecordWav:1.2.3'
}
```

### 3. Declare the permission

```xml
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

## 📖 Usage

### 1. Standard recording (WAV) — Java

```java
Recorder recorder = MsRecorder.wav(
    new File(savePath),
    new AudioRecordConfig(), // defaults: MIC / 44100Hz / mono / 16-bit
    new PullTransport.Default()
        .setOnAudioChunkPulledListener(audioChunk -> {
            // Invoked on the main thread — safe to update UI directly
            Log.d("RecordWav", "volume: " + audioChunk.maxAmplitude());
        })
);

recorder.startRecording();  // start
recorder.pauseRecording();  // pause
recorder.resumeRecording(); // resume
recorder.stopRecording();   // stop and write the WAV header
```

### 2. Custom recording config

```java
AudioRecordConfig config = new AudioRecordConfig(
    MediaRecorder.AudioSource.MIC,  // audio source
    44100,                          // sample rate: 44100 / 22050 / 16000 / 11025 Hz, etc.
    AudioFormat.CHANNEL_IN_MONO,    // mono; use CHANNEL_IN_STEREO for stereo
    AudioFormat.ENCODING_PCM_16BIT  // 8-bit / 16-bit
);
```

| Parameter | Default | Options |
| --- | --- | --- |
| `audioSource` | `MediaRecorder.AudioSource.MIC` | Any audio source supported by `MediaRecorder.AudioSource` |
| `sampleRateInHz` | `44100` | 44100 / 22050 / 16000 / 11025 Hz and other device-supported rates |
| `channelConfig` | `AudioFormat.CHANNEL_IN_MONO` | `CHANNEL_IN_MONO` / `CHANNEL_IN_STEREO` |
| `audioFormat` | `AudioFormat.ENCODING_PCM_16BIT` | `ENCODING_PCM_8BIT` / `ENCODING_PCM_16BIT` |

### 3. Skip silence (Noise mode) — Kotlin

```kotlin
val recorder = MsRecorder.wav(
    File(savePath),
    AudioRecordConfig(),
    PullTransport.Noise()
        .setSilenceTimeThreshold(200) // tolerable silence (ms) that is still written
        .setPushTimeThreshold(500)    // report silence only after it lasts this long
        .setOnAudioChunkPulledListener { audioChunk ->
            Log.d("RecordWav", "volume: ${audioChunk.maxAmplitude()}")
        }
        .setOnSilenceListener { silenceTime, discardTime ->
            Log.d("RecordWav", "silence ${silenceTime}ms, discarded ${discardTime}ms")
        }
)

recorder.startRecording()
recorder.pauseRecording()
recorder.resumeRecording()
recorder.stopRecording()
```

- Only voiced segments are written to the file; silent parts are dropped, so recordings stay compact.
- Amplitude threshold is built in (samples above 2700 count as voiced) and data is processed as 16-bit PCM, so `ENCODING_PCM_16BIT` is recommended.
- Defaults: `silenceTimeThreshold = 200ms`, `pushTimeThreshold = 500ms`.

### 4. Record PCM

Use `MsRecorder.pcm(file, config, transport)`. The API is identical to WAV; output is raw PCM data without a WAV header.

```java
Recorder recorder = MsRecorder.pcm(
    new File(savePath),
    new AudioRecordConfig(),
    new PullTransport.Default()
);
```

### 5. Play WAV files

```kotlin
// Option 1: ready-to-use player dialog (play/pause, progress bar, duration)
PlayDialog(activity).addWavFile(file).showDialog()

// Option 2: UI-less playback control
val playUtils = PlayUtils().setPlayStateChangeListener { isPlaying ->
    // playback state changed
}
playUtils.startPlaying(file.absolutePath)
playUtils.pausePlay()
playUtils.stopPlaying()

// Option 3: hand off to the system player
val intent = Intent(Intent.ACTION_VIEW).apply {
    setDataAndType(Uri.fromFile(file), "audio/*")
}
startActivity(intent)
```

### 6. Parse WAV files

```kotlin
val reader = WaveFileReader(file.absolutePath)
if (reader.isSuccess) {
    Log.d("RecordWav", "sample rate: ${reader.sampleRate}")
    Log.d("RecordWav", "channels: ${reader.numChannels}")
    Log.d("RecordWav", "bits per sample: ${reader.bitPerSample}")
    Log.d("RecordWav", "samples: ${reader.dataLen}")
    val data: Array<IntArray> = reader.data // data[channel][sample]
} else {
    // not a valid WAV file
}

// Quickly grab single-channel samples, e.g. for drawing a waveform
val samples: IntArray? = WaveFileReader.readSingleChannel(file.absolutePath)
```

### 7. Permission note

`MsRecorder.wav()` / `MsRecorder.pcm()` require the `RECORD_AUDIO` permission. If permission is missing or `AudioRecord` fails to initialize, an exception with a clear reason is thrown — request the permission before creating a recorder.

## 🧩 API Reference

| Class / Interface | Purpose | Key methods |
| --- | --- | --- |
| `MsRecorder` | Recorder factory | `wav(file, config, transport)`, `pcm(file, config, transport)` |
| `Recorder` | Recording control | `startRecording()`, `pauseRecording()`, `resumeRecording()`, `stopRecording()` |
| `AudioRecordConfig` | Recording config | `audioSource`, `sampleRateInHz`, `channelConfig`, `audioFormat` |
| `PullTransport.Default` | Continuous recording | `setOnAudioChunkPulledListener(...)` |
| `PullTransport.Noise` | Skip-silence recording | `setOnAudioChunkPulledListener(...)`, `setOnSilenceListener(...)`, `setSilenceTimeThreshold(...)`, `setPushTimeThreshold(...)` |
| `AudioChunk` | Audio data chunk | `maxAmplitude()`, `toBytes()`, `toShorts()` |
| `PlayUtils` | Playback control (no UI) | `startPlaying(path)`, `pausePlay()`, `stopPlaying()`, `isPlaying()` |
| `PlayDialog` | Playback dialog | `addWavFile(file)`, `showDialog()` |
| `WaveFileReader` | WAV parser | `isSuccess()`, `getSampleRate()`, `getNumChannels()`, `getBitPerSample()`, `getDataLen()`, `getData()`, `readSingleChannel(path)` |

## 📝 Notes

- Recording and file writing run on a single background thread; audio chunk / silence callbacks are dispatched via a main-thread `Handler`, so UI updates are safe.
- The WAV header is written back when `stopRecording()` is called — always stop recording before using the output file.
- `WaveFileReader` loads all samples into memory (`data[channel][sample]`), which is suitable for short clips; for very long files, prefer streaming reads.

## 📁 Project Structure

```text
RecordWav/
├── recorder/   # Core library: recording / playback / parsing (published to JitPack)
├── app/        # Demo app: Kotlin + Java UI implementations
└── screens/    # Screenshots and demo APK
```

## 🤝 Contributing

Issues and pull requests are welcome! If this project helps you, please give it a ⭐ **Star**.

## 📄 License

[MIT License](LICENSE) © 2026 邵帅
