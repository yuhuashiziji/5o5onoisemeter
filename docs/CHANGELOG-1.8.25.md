# 5o5o噪音计免费版 · Android 1.8.25

## 从 1.8.17 到 1.8.25

这份说明汇总上次 GitHub 正式版以来的变化，包含中间测试版本，直至免费版 1.8.25。

### 持续监测，按事件回看

- 除了敲击和连续冲击，监测时还会留意持续声音和低频增强。可按现场情况选择灵敏、常规或保守。
- 重新设计监测页。录制计时、电量、可用空间和预览开关集中显示，手动标记与停止按钮固定在底部。收起预览仍会录像。
- 波形随录制时间切换显示范围，最长显示最近 5 分钟。点击近期事件即可回放，也可以查看全部事件。
- 停止保存后，可标记已确认、已排除或未确认，填写复核依据，并在同一次监测中查找相似片段。声音相似不能证明来自同一台设备。
- 可按次删除监测历史与关联文件。删除前请确认需要保留的片段已备份。
- 修复重新进入页面后电量、存储及波形显示缺失的问题。旧记录未保存的波形无法补回。

### 普通录像，按需要选清晰度

- 新增 480p、720p 和 1080p 三档，记住上次选择，实际可用档位取决于相机及编码器。持续监测仍使用独立的低帧率设置。
- 画面中可查看三个频率峰值。改善录像模糊与部分机型的画面旋转问题。视频库支持回看和删除。
- 普通录像与持续监测都可以选择记录测量地址。默认关闭，长按地址栏可手动填写。自动解析可能使用联网定位服务，分享前请检查地址、声音与画面。

### 内置麦克风，单独修正声级

- 在「设置 → 基础 → 音频设置 → 内置麦克风修正」中输入本机修正值。默认附加修正为 0 dB，作用于首页与普通录像，原始 WAV 不变。
- 调整后重新统计最小值、平均值和最大值。修复启动初期无效读数被计入最小值的问题。单点核对不能保证其他声级下的准确度。

### 红杉松针与圣诞环境音

- 默认主题改为红杉松针，加入节日图标、启动动画与短音乐。
- 圣诞环境音独立成页。壁炉暖夜、北欧雪夜、冬日松林、雪夜木屋和圣诞雨夜可搭配音乐，支持定时关闭。
- 风扇工具支持熄屏播放、自定义时长与定时关闭。开始测量前请关闭背景声音。

### 升级提示

已安装 1.8.17 且开启启动更新检查的用户，可在正式发布后打开应用检查更新，按安卓提示确认安装。也可以下载本页 APK 覆盖安装。请先停止监测并保存记录。

## Changes from 1.8.17 to 1.8.25

Cumulative changes since the last GitHub release, through Free Edition.

- **Continuous monitoring.** Review impacts, sustained sounds and low-frequency increases. Choose a sensitivity level, hide the preview while recording, and see battery, storage and recent markers. New sessions retain up to five minutes of waveform history when reopened.
- **Event review.** Replay a marker, confirm or exclude an event, record your reasoning and look for similar clips within that session. Similarity does not establish a common source. Back up important files before deleting sessions.
- **Standard video.** Choose 480p, 720p or 1080p where supported. View three frequency peaks, browse recordings and delete clips. Improved sharpness and orientation. Continuous monitoring keeps its separate low frame rate.
- **Optional address.** Both modes support manual entry. Automatic address lookup may use online services. Check the address and recording before sharing.
- **Built-in mic correction.** Set a device-specific adjustment under Audio. It defaults to 0 dB and applies to the dashboard and standard video. Statistics restart after adjustment. Startup readings no longer distort the minimum. Raw WAV data is unchanged.
- **Holiday edition.** New default Redwood theme, seasonal startup and a dedicated page with five ambient scenes and optional music. The fan supports screen-off playback and a sleep timer.
- **Upgrading.** Save recordings first. After release, users on 1.8.17 can check on launch if enabled or install the APK manually. Android requires installation confirmation.

## Music credits

Silent Night · Jingle Bells Calm · Wish Background
Kevin MacLeod (incompetech.com)
https://incompetech.com/wordpress/2011/12/it-is-the-season/
Licensed under Creative Commons: By Attribution 4.0
https://creativecommons.org/licenses/by/4.0/
Transcoded and normalized. Wish Background: first 3 minutes with fade-out. Intro: short excerpt with fade-out.
