# 茄子！

随手写的一个 macOS 小工具：截图、录屏、改两张图，扔菜单栏里随用随取。没打算做成大软件，纯自用向。

- 区域 / 全屏截图，截完能直接画框、画圈、箭头、铅笔、文字
- 拖选区时停一下会冒出放大镜，能看到起点/终点像素坐标；框出来之后还能拖四边四角微调，或者捏住中间的小圆点整块挪
- 录屏：整屏或区域，可选系统声音 + 麦克风（系统声音要 macOS 15 起）
- 菜单栏杂货铺：网络信息、便签、隐藏文件开关、重启 Finder、开机自启
- 图标随你换：斑斑 / 乔治 / 茄子 / 黑黑 / 胡子，或者上传自己的方形 PNG
- 便签：多张可折叠的便签条 + 待办清单，右键可新建 / 折叠 / 置顶 / 删除
- 2027 元旦特别版：12/29 到 1/2 菜单顶端下雪 + 金色像素 2027，设置里可改自动 / 开 / 关
- 几套半透明暗色主题
- 自带更新器：点一下「检查更新」，它自己下载 → 校验 sha256 → 替换 → 重启

## 下载

当前版本：**[茄子！-1.25.0-universal.zip](./茄子！-1.25.0-universal.zip)**（2.5 MB）

1. 解压，把 `茄子！.app` 拖进「应用程序」
2. 第一次打开若提示「无法验证开发者」，右键 →「打开」即可（自签名，没有苹果开发者证书）
3. 要求 macOS 12.3+，Intel / Apple Silicon 通用

版本号以 [update.json](./update.json) 为准，App 里的「检查更新」也是读它。

---

# 茄子！ (English)

A tiny macOS utility I wrote for myself: screenshots, screen recording, and a few menu bar conveniences. Not trying to be a big app.

- Region / full-screen capture, annotate right on the shot (rect, circle, arrow, pencil, text)
- Pause while dragging and a magnifier shows up with start/end pixel coordinates; the frame can then be resized from edges/corners or moved by its center handle
- Screen recording: full screen or a region, with system audio + microphone (system audio needs macOS 15+)
- Menu bar extras: network info, sticky note, toggle hidden files, restart Finder, launch at login
- Swappable app icon (presets or your own square PNG)
- Sticky notes: multiple foldable notes with checklists; right-click to create, fold, pin or delete
- 2027 New Year special: a pixelated 2027 banner with snowfall at the top of the menu from Dec 29 to Jan 2 (Auto / On / Off in Settings)
- A few translucent dark themes
- Built-in updater: one click — it downloads, verifies the sha256, replaces itself and relaunches

## Download

Current build: **[茄子！-1.25.0-universal.zip](./茄子！-1.25.0-universal.zip)** (2.5 MB)

Unzip, drag `茄子！.app` into Applications. If macOS complains it cannot verify the developer, right-click → Open (the app is self-signed, no Apple Developer certificate). Requires macOS 12.3+, universal (Intel + Apple Silicon).

The version of record is [update.json](./update.json) — the in-app "检查更新 / Check for Updates" reads it too.
