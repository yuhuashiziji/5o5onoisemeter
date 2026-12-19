<div align="center">

# 5o5o Noise Meter

**See sound change. Keep a record of the scene.**

Free Edition · Android · 1.8.25

[English](README.md) · [简体中文 / Full Chinese Guide](README.zh-CN.md)

[Download APK](https://github.com/yuhuashiziji/5o5onoisemeter/releases/download/v1.8.25/5o5o-noisemeter-1.8.25.apk) · [Website](https://www.5o5o.com/) · [Issues](https://github.com/yuhuashiziji/5o5onoisemeter/issues)

![5o5o Noise Meter product illustration](images/5o5o-1.8.25-banner.jpg)

*Composite of app screens with a simulated winter camera view.*

</div>

An Android tool for observing frequency content, recurring hums and sound changes, with screenshots, original WAV recording and video documentation. Keep the input, placement and conditions consistent when comparing records. Frequency alone cannot identify a source, direction or distance.

The default spectrum refresh interval is 100 ms.

## Changes from 1.8.17 to 1.8.25

Cumulative changes since the last GitHub release, through Free Edition.

- **Continuous monitoring.** Review impacts, sustained sounds and low-frequency increases. Choose a sensitivity level, hide the preview while recording, and see battery, storage and recent markers. New sessions retain up to five minutes of waveform history when reopened.
- **Event review.** Replay a marker, confirm or exclude an event, record your reasoning and look for similar clips within that session. Similarity does not establish a common source. Back up important files before deleting sessions.
- **Standard video.** Choose 480p, 720p or 1080p where supported. View three frequency peaks, browse recordings and delete clips. Improved sharpness and orientation. Continuous monitoring keeps its separate low frame rate.
- **Optional address.** Both modes support manual entry. Automatic address lookup may use online services. Check the address and recording before sharing.
- **Built-in mic correction.** Set a device-specific adjustment under Audio. It defaults to 0 dB and applies to the dashboard and standard video. Statistics restart after adjustment. Startup readings no longer distort the minimum. Raw WAV data is unchanged.
- **Holiday edition.** New default Redwood theme, seasonal startup and a dedicated page with five ambient scenes and optional music. The fan supports screen-off playback and a sleep timer.
- **Upgrading.** Save recordings first. After release, users on 1.8.17 can check on launch if enabled or install the APK manually. Android requires installation confirmation.

[更新说明 / Release notes](docs/CHANGELOG-1.8.25.md)

## 1.8.25 app screenshots

Actual Chinese-language screens from the Android test device. Readings reflect capture conditions.

| Spectrum and waterfall | Standard video |
| --- | --- |
| <img src="images/home-1.8.25.jpg" alt="1.8.25 home screen" width="340"> | <img src="images/video-1.8.25.jpg" alt="1.8.25 video screen" width="340"> |


## Features

| Feature | Purpose |
| --- | --- |
| Spectrum and peak hold | Observe prominent components and previous peaks |
| Waterfall | Follow frequency content over time; gesture zoom |
| Sound level reference | Observe an A-weighted estimate, subject to device calibration |
| Input / low-frequency observation | Check the input and observe a target band |
| Screenshots, WAV and video | Retain a view, original audio or footage with optional overlays |
| Continuous video | Preview, timer, battery/storage display, manual bookmarks and candidate event review |
| External microphone files | Select a compatible input and bind its matching response file |
| Fan sounds | Background fan sounds with screen-off playback and a configurable sleep timer |
| Update channels | GitHub and the official website, with system-confirmed installation |

The independent Discovery edition's analysis-package, start/stop long-recording and history-comparison workflows are not part of this free edition.

## Install and upgrade

The PDF manual and the 1.8.17 ZIP in the repository are earlier-version materials. For current instructions use this page, and download 1.8.25 from [Releases](https://github.com/yuhuashiziji/5o5onoisemeter/releases/tag/v1.8.25).


Android 5.0 or later is required. Camera, video encoding and USB input support depend on the device.

1. Download the APK using the GitHub link above. GitHub's automatic source archives are not installers or the latest private development source.
2. Allow installation from your browser or file manager when Android requests it.
3. Grant microphone access. Camera access is needed for video.
4. Prefer installing over the old app, keeping the same package and signing identity. Back up important files. Investigate signature conflicts before uninstalling or clearing data.

This repository distributes releases, documentation and issue reports. Free personal use does not mean an open-source license.

## First recording

Place the phone on a stand, keep the microphone unobstructed, and wait for handling sounds to settle. Confirm that the graph changes. Select the physical external input when using a USB microphone. Capture a screenshot, start/stop a WAV recording, or open video and tap Start. Opening the app or preview does not automatically save a recording.

Keep position, orientation, input, calibration profile and settings consistent. Note room conditions and event times separately.

## Read the display

| Display | Meaning |
| --- | --- |
| Hz | Frequency; a peak is not a source diagnosis |
| dBFS | Digital signal level relative to full scale, not absolute sound pressure |
| dB(A) | An A-weighted reference estimate, affected by hardware and level calibration |
| Peak hold | Previous peak envelope, not necessarily a continuous sound |
| Waterfall time | Time before the latest row; −8.6 s means roughly 8.6 seconds earlier |
| Waterfall color | Digital level under the selected display range |

Normal, Weak, Strong and Wide ranges change visibility. Weak mode does not improve the microphone's physical sensitivity or establish that every line is an environmental sound. Device noise may also become visible.

## External microphone and file calibration

Open **Settings → Basic → Choose recording input**, select the physical microphone, then open the file-calibration page. Confirm its serial number, import the matching file and confirm binding. Check that correction is enabled. Recheck after unplugging or changing inputs; bind again if the profile no longer matches.

An earlier release was tested with a Dayton Audio iMM-6C on one Android 12 phone. The 1.8.25 release checks focused on the built-in microphone. This is not a compatibility guarantee for all USB devices. A frequency-response file corrects relative response; it does not automatically establish absolute dB(A) accuracy. File correction does not require a sound calibrator at the scene. Do not assign an arbitrary room level as calibration. Original WAV samples are preserved; correction applies to analysis.

## Audio and video

Ordinary audio recording should remain in the foreground. Pausing the graph does not mean recording has stopped. Wait for saving before starting another operation.

For video, check framing and orientation and choose overlays before starting. Make a short test clip on your device.

For continuous monitoring, check space and battery, start recording and verify the timer. Candidate automatic markers require review; they do not identify a source. Use manual bookmarks when useful. Stop and wait for saving. Hiding the preview does not stop recording. Keep the monitoring page open; reliable locked-screen overnight operation is not promised.

| Files | Shared storage folder |
| --- | --- |
| PNG | `Pictures/5o5o噪音计` |
| WAV | `Music/5o5o噪音计` |
| MP4 | `Movies/5o5o噪音计` |
| Continuous footage | `Movies/5o5o噪音计/持续监测` |

Use the gallery or file manager to review and share. Search for `5o5o` if needed. Review private voices and images before sharing.

## Settings and updates

Basic settings contain language, input, calibration, sampling, refresh, display ranges, themes, screen-awake and update controls. Advanced settings expose analysis options, smoothing, peak reset and separate display/capture resets. Begin with defaults. Stop fan playback before measuring.

From 1.8.17 onward, launch checks can offer a newer version from GitHub or the official website. Download inside the app, grant installation-source permission if requested and confirm in Android. Updates are not silent installations. Disable **Check updates on launch** to stop automatic checks/downloads. Network failure does not prevent basic recording; try again on a later launch. Installed or older cached packages are cleared.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Graph is frozen | Pause state, microphone permission, other apps using the input |
| USB microphone is not selected | Choose the physical input and confirm the actual route |
| Calibration mismatch | Input identity, matching serial and binding |
| Weak or bright waterfall | Try another display range without changing capture conditions |
| Saved file is missing | Saving completion, folder, permissions and free space |
| Video orientation issue | Phone orientation and a short saved test clip |
| Update does not appear | Switch, connectivity and whether a newer version exists |
| Installation blocked | Official package source and Android installation permission |

## Privacy and permissions

Captured audio, pictures and videos stay on the phone; the app does not proactively upload them. Update queries/downloads contact GitHub or the website, which may receive normal network request information. Sharing uses the other app you choose.

Microphone permission supports analysis/recording; camera supports video; optional location access supports address lookup (manual entry does not require it); notifications show playback and monitoring status; storage permissions apply on relevant Android versions; network supports updates and optional address lookup; installation-source authorization supports user-confirmed upgrades.

## Validation and limits

The test phone used 4 KB memory pages. Compatibility with 16 KB page devices has not been verified.


Phone audio paths vary. The app does not replace a calibrated professional sound level meter and cannot establish a source's identity or a legal noise violation from a graph alone.

## License and support

Free personal use with attribution; see [LICENSE.txt](LICENSE.txt). Third-party components retain their own licenses. Author: 雨花石子记 / Yuhuashiziji.

For [issue reports](https://github.com/yuhuashiziji/5o5onoisemeter/issues/new), include version, phone, Android version, input, reproduction steps and the full error. Remove personal information; never submit private keys or passwords.
