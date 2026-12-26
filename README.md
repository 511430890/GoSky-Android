# GoSky · Android 相机与视频

GoSky 的 Android 多模块工程，涵盖设备画面预览、拍照、录像和本地媒体回放。看应用交互可以先读 `app`，看视频接入则从依赖模块入手。

## 按功能找代码

| 任务 | 阅读入口 |
| --- | --- |
| 查看应用入口与页面注册 | [HomeActivity](app/src/main/java/cn/com/buildwin/gosky/activities/HomeActivity.java) · [AndroidManifest](app/src/main/AndroidManifest.xml) |
| 阅读相机操作界面 | [ControlPanelActivity](app/src/main/java/cn/com/buildwin/gosky/activities/ControlPanelActivity.java) |
| 查看视频回放页面 | [VideoActivity](app/src/main/java/cn/com/buildwin/gosky/activities/VideoActivity.java) |
| 了解 USB 相机与视频模块 | [libusbcamera](libusbcamera/) · [FHapp](FHapp/) |
| 查看播放器和平台依赖 | [ijkplayer-java](ijkplayer-java/) · [ijkplayer-media](ijkplayer-media/) · [settings.gradle](settings.gradle) |

## 工程环境

[app/build.gradle](app/build.gradle) 定义了 `all32` 和 `all64` 两组构建变体。检查设备兼容性时，需要同时核对变体依赖、ABI 过滤条件与实际打包的原生库。

这是保留原始依赖的历史工程，包含本地 AAR、原生库和特定硬件接口。仓库未附带 Gradle Wrapper，导入时请使用本机 SDK 路径。没有配套设备时，建议先阅读界面和播放模块，设备预览与录制需要另行实机验证。
