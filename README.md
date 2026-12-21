<div align="center">

# RecordWav

**轻量级 Android WAV / PCM 音频录制库**

录制 · 暂停续录 · 跳过静音 · 实时音频流回调 · 播放 · 解析，一套 API 全部搞定

[![API](https://img.shields.io/badge/API-21%2B-brightgreen.svg?style=flat-square)](https://android-arsenal.com/api?level=21)
[![JitPack](https://jitpack.io/v/shaoshuai904/RecordWav.svg)](https://jitpack.io/#shaoshuai904/RecordWav)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84.svg?style=flat-square&logo=android&logoColor=white)](#)
[![GitHub Stars](https://img.shields.io/github/stars/shaoshuai904/RecordWav.svg?style=flat-square&logo=github)](https://github.com/shaoshuai904/RecordWav/stargazers)

简体中文 | [English](README-EN.md)

[📱 下载 Demo APK](screens/app_v1.2.3.apk?raw=true) · [🚀 快速开始](#-快速开始) · [📖 使用指南](#-使用指南) · [🧩 API 速查](#-api-速查)

</div>

---

## ✨ 为什么选择 RecordWav

| 能力 | 说明 |
| --- | --- |
| 🎙️ **完整录制控制** | `startRecording()` / `pauseRecording()` / `resumeRecording()` / `stopRecording()`，暂停后继续录制无缝衔接同一个文件 |
| 🤫 **跳过静音区** | 内置 `PullTransport.Noise` 模式：低于阈值的静默片段自动丢弃，只保留「有声」部分，录音文件更小更紧凑；可容忍静默时长、静默回调阈值均可配置 |
| 📊 **实时音频流回调** | 每块音频数据都会回调到主线程，直接拿 `maxAmplitude()` 计算音量/分贝，或用 `toBytes()` / `toShorts()` 获取原始 PCM 数据，几行代码实现声波动画、音量条或流式语音识别 |
| 🎧 **播放** | 提供开箱即用的 `PlayDialog` 播放弹窗（播放/暂停、进度条、时长显示）与无 UI 的 `PlayUtils` 播放控制，也可调起系统播放器 |
| 🔍 **WAV 解析** | `WaveFileReader` 解析标准 WAV 文件：采样率、声道数、位深、采样点数，以及按声道拆分的完整 PCM 采样数据 |
| ⚙️ **参数灵活配置** | 音频源、采样率（44100 / 22050 / 16000 / 11025 Hz 等）、单/双声道、8/16 bit 位深均可自由配置，缓冲区大小自动计算 |
| 🪶 **轻量无第三方依赖** | 核心库仅依赖 `androidx.annotation`，`minSdk 21`，编译/目标 SDK 35，一行依赖即可接入任意 Android 项目 |
| 🧑‍💻 **Kotlin / Java 双示例** | Demo 工程同时提供 Kotlin 与 Java 两套完整界面实现，对照即用 |

> **典型场景**：语音笔记、会议纪要、采访录音、语音识别采集端、音量/波形可视化、音频教学演示等。

## 📸 界面预览

<p align="center">
  <img src="screens/show_02.png" width="86%" alt="RecordWav Demo 界面：开始、暂停、继续录制" />
</p>
<p align="center"><sub>Demo 演示：开始 · 暂停 · 继续 · 停止，支持跳过静默区与录音参数配置</sub></p>

## 📦 快速开始

**环境要求**

- Android 5.0（API 21）及以上
- 已启用 AndroidX（`android.useAndroidX=true`）
- 录音需要 `RECORD_AUDIO` 权限（Android 6.0+ 请动态申请）

### 1. 添加 JitPack 仓库

**`settings.gradle`（Gradle 7+ 推荐）**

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
<summary>旧版 Gradle：在根目录 <code>build.gradle</code> 中配置</summary>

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

### 2. 添加依赖

[![JitPack](https://jitpack.io/v/shaoshuai904/RecordWav.svg)](https://jitpack.io/#shaoshuai904/RecordWav)

```groovy
dependencies {
    implementation 'com.github.shaoshuai904:RecordWav:1.2.3'
}
```

### 3. 声明权限

```xml
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

## 📖 使用指南

### 1. 普通录音（WAV）— Java

```java
Recorder recorder = MsRecorder.wav(
    new File(savePath),
    new AudioRecordConfig(), // 默认配置：MIC / 44100Hz / 单声道 / 16bit
    new PullTransport.Default()
        .setOnAudioChunkPulledListener(audioChunk -> {
            // 回调已在主线程，可直接更新 UI
            Log.d("RecordWav", "当前音量: " + audioChunk.maxAmplitude());
        })
);

recorder.startRecording();  // 开始
recorder.pauseRecording();  // 暂停
recorder.resumeRecording(); // 继续
recorder.stopRecording();   // 停止并写入 WAV 文件头
```

### 2. 自定义录音参数

```java
AudioRecordConfig config = new AudioRecordConfig(
    MediaRecorder.AudioSource.MIC,  // 音频源
    44100,                          // 采样率：44100 / 22050 / 16000 / 11025 Hz 等
    AudioFormat.CHANNEL_IN_MONO,    // 单声道；CHANNEL_IN_STEREO 为立体声
    AudioFormat.ENCODING_PCM_16BIT  // 8bit / 16bit
);
```

| 参数 | 默认值 | 可选值 |
| --- | --- | --- |
| `audioSource` | `MediaRecorder.AudioSource.MIC` | 任意 `MediaRecorder.AudioSource` 支持的音频源 |
| `sampleRateInHz` | `44100` | 44100 / 22050 / 16000 / 11025 Hz 等设备支持的采样率 |
| `channelConfig` | `AudioFormat.CHANNEL_IN_MONO` | `CHANNEL_IN_MONO`（单声道）/ `CHANNEL_IN_STEREO`（立体声） |
| `audioFormat` | `AudioFormat.ENCODING_PCM_16BIT` | `ENCODING_PCM_8BIT` / `ENCODING_PCM_16BIT` |

### 3. 跳过静音区（Noise 模式）— Kotlin

```kotlin
val recorder = MsRecorder.wav(
    File(savePath),
    AudioRecordConfig(),
    PullTransport.Noise()
        .setSilenceTimeThreshold(200) // 可容忍的静默时长（ms），其间仍然写入
        .setPushTimeThreshold(500)    // 静默超过该时长才触发 onSilence 回调
        .setOnAudioChunkPulledListener { audioChunk ->
            Log.d("RecordWav", "当前音量: ${audioChunk.maxAmplitude()}")
        }
        .setOnSilenceListener { silenceTime, discardTime ->
            Log.d("RecordWav", "静默 ${silenceTime}ms，丢弃 ${discardTime}ms")
        }
)

recorder.startRecording()
recorder.pauseRecording()
recorder.resumeRecording()
recorder.stopRecording()
```

- 只把「有声」片段写入文件，静默片段被丢弃，生成的录音文件非常紧凑。
- 内置振幅阈值判断（采样振幅超过 2700 视为有声），按 16bit PCM 处理，建议使用 `ENCODING_PCM_16BIT`。
- 默认 `silenceTimeThreshold = 200ms`，`pushTimeThreshold = 500ms`。

### 4. 录制 PCM

使用 `MsRecorder.pcm(file, config, transport)`，其余 API 与 WAV 完全一致，得到的是不含 WAV 文件头的裸 PCM 数据。

```java
Recorder recorder = MsRecorder.pcm(
    new File(savePath),
    new AudioRecordConfig(),
    new PullTransport.Default()
);
```

### 5. 播放 WAV

```kotlin
// 方式一：开箱即用的播放弹窗（播放 / 暂停、进度条、时长显示）
PlayDialog(activity).addWavFile(file).showDialog()

// 方式二：无 UI 的播放控制
val playUtils = PlayUtils().setPlayStateChangeListener { isPlaying ->
    // 播放状态变化
}
playUtils.startPlaying(file.absolutePath)
playUtils.pausePlay()
playUtils.stopPlaying()

// 方式三：交给系统播放器
val intent = Intent(Intent.ACTION_VIEW).apply {
    setDataAndType(Uri.fromFile(file), "audio/*")
}
startActivity(intent)
```

### 6. 解析 WAV 文件

```kotlin
val reader = WaveFileReader(file.absolutePath)
if (reader.isSuccess) {
    Log.d("RecordWav", "采样率: ${reader.sampleRate}")
    Log.d("RecordWav", "声道数: ${reader.numChannels}")
    Log.d("RecordWav", "位深: ${reader.bitPerSample} bit")
    Log.d("RecordWav", "采样点数: ${reader.dataLen}")
    val data: Array<IntArray> = reader.data // data[声道][采样点]
} else {
    // 不是标准的 WAV 文件
}

// 快速获取单声道采样，可用于绘制波形等
val samples: IntArray? = WaveFileReader.readSingleChannel(file.absolutePath)
```

### 7. 权限提示

`MsRecorder.wav()` / `MsRecorder.pcm()` 需要 `RECORD_AUDIO` 权限；若未授权或 `AudioRecord` 初始化失败，会抛出异常并给出原因说明，请在调用前完成权限申请。

## 🧩 API 速查

| 类 / 接口 | 作用 | 关键方法 |
| --- | --- | --- |
| `MsRecorder` | 录音器工厂 | `wav(file, config, transport)`、`pcm(file, config, transport)` |
| `Recorder` | 录制控制 | `startRecording()`、`pauseRecording()`、`resumeRecording()`、`stopRecording()` |
| `AudioRecordConfig` | 录音参数配置 | `audioSource`、`sampleRateInHz`、`channelConfig`、`audioFormat` |
| `PullTransport.Default` | 连续录制 | `setOnAudioChunkPulledListener(...)` |
| `PullTransport.Noise` | 跳过静音录制 | `setOnAudioChunkPulledListener(...)`、`setOnSilenceListener(...)`、`setSilenceTimeThreshold(...)`、`setPushTimeThreshold(...)` |
| `AudioChunk` | 音频数据块 | `maxAmplitude()`、`toBytes()`、`toShorts()` |
| `PlayUtils` | 播放控制（无 UI） | `startPlaying(path)`、`pausePlay()`、`stopPlaying()`、`isPlaying()` |
| `PlayDialog` | 播放弹窗 | `addWavFile(file)`、`showDialog()` |
| `WaveFileReader` | WAV 解析 | `isSuccess()`、`getSampleRate()`、`getNumChannels()`、`getBitPerSample()`、`getDataLen()`、`getData()`、`readSingleChannel(path)` |

## 📝 注意事项

- 录音与文件写入在后台单线程执行，音频块/静默回调通过主线程 `Handler` 派发，可直接更新 UI。
- WAV 文件头在 `stopRecording()` 时回写，请务必在停止后再使用录音文件。
- `WaveFileReader` 会将全部采样读入内存（`data[声道][采样点]`），适合短音频解析；超长音频建议自行流式读取。

## 📁 项目结构

```text
RecordWav/
├── recorder/   # 核心库：录制 / 播放 / 解析（发布至 JitPack）
├── app/        # Demo 应用：Kotlin + Java 双版本界面
└── screens/    # 界面截图与 Demo APK
```

## 🤝 贡献与支持

欢迎提交 Issue 和 Pull Request！如果这个项目对你有帮助，欢迎点一个 ⭐ **Star** 支持一下。

## 📄 License

[MIT License](LICENSE) © 2026 邵帅
