# InWeb（Android TV · WebView）

用系统 WebView 播放直播网站的 Android TV 应用，不需要额外内核。打开就是上一个在看的频道，
按 OK 呼出频道面板换台，频道和登录网址都在手机上配置。

当前版本 **0.0.1**，安装包在 [Releases](https://github.com/liqiangsky/webview-tv/releases) 里。

## 最低支持版本

- **Android 5.0（API 21）** 及以上，手机、平板、电视盒子、Android TV 都能装。
- 播放靠设备自带的 WebView（`Chromium`）。Android 5.0 起系统 WebView 可以单独升级，
  但从没更新过的老设备可能还停在很旧的版本，现代直播站点会跑不起来——
  进「设置 → 应用 → Android System WebView」更新一下，或者用 Android 7.0 以上的设备。
- Android 4.4 及以下不支持：那上面的 WebView 冻在 Chromium 30 且无法升级，MSE 和现代 JS 都缺。
- 编译用 `minSdk 21` / `targetSdk 35`。

## 构建与安装

```bash
# 需要 JDK 17 + Android SDK（compileSdk/targetSdk 35，minSdk 21），SDK 路径写在 local.properties
./gradlew assembleDebug

adb connect <设备IP>:5555      # 无线调试时才需要
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

正式包走 tag：推一个 `v1.2.3` 形式的 tag，GitHub Actions 会按 tag 算出版本号和递增的
`versionCode`，签名后把 APK 挂到 Release 上（签名用的 keystore 放在仓库 Secret 里，不进代码）。

## 遥控器

| 按键 | 作用 |
| --- | --- |
| OK | 呼出/收起频道面板；播放出错时按 OK 呼出列表换台 |
| 上 / 下 | 在频道列表里选台 |
| 左 / 右 | 换分组 |
| 返回 | 收起面板；面板已关时连按两次退出应用 |

切台后会出现黑底过渡屏（频道名 + 「正在连接…」），画面出来自动消失；
15 秒还没出画面会显示「该频道暂时无法播放」，按 OK 换台即可。

触屏设备也一样：点屏幕呼出面板，点频道行直接切台，点组头两边的箭头换分组。

## 手机配置

设备面板右列有二维码、`<设备IP>:8723` 和 4 位配对码。手机连同一个 WiFi，扫码打开配置页，
输入配对码后可以：

- 增删改频道和分组，或整段导入 / 清空
- 管理「登录网址」：设备上没法打字，点条目右边的「打开」，设备会打开那个网页，
  再用手机当鼠标完成登录（配置页的「设备遥控」页）
- 换配对码
- 直接点频道名让设备切台
- 设置页里还有：节目单源、站点脚本（按网址片段注入 JS）、脚本缓存清理、开发者调试开关

改动保存后设备上的面板会立刻更新。

## 备份与恢复

配置页「设置 → 备份与恢复」可以把整个应用的数据导出成一个 `.json`：频道与分组（含空分组、
清晰度和来源）、网站登录、站点脚本与绑定、节目单源、开发者开关、上次在看的频道。
脚本缓存不备份，它随时能重新生成。

恢复是**整份覆盖**，不做合并：先选文件、看清里面有多少分组频道和备份时间，再点「覆盖并恢复」
并二次确认。文件不是本应用导出的、或者只有外壳没有内容，会直接拒绝，现有数据不动。

## 频道数据

存在设备的 `/sdcard/Android/data/com.inweb.tv/files/`（`applicationId` 改名前的旧版本在 `com.tvlive.web` 下，
换 ID 装上新版后两者互不相干，需要时把文件搬过去），卸载应用会清掉。也可以在电脑上直接推文件：

- `channels.txt`：DIYP txt 格式，`分组名,#genre#` 开头，每行
  `频道名称,频道地址[,台标位[,清晰度[,来源]]]`——第三列是 DIYP 的台标位，应用里没有对应字段，
  读的时候跳过、写的时候用频道名占位；清晰度缺省为 `HD`，来源缺省为空；地址后面可以接 `$分组名`。
- `logins.txt`：每行 `名称,地址`，只在手机配置页里用

```bash
adb push channels.txt /sdcard/Android/data/com.inweb.tv/files/channels.txt
```

应用本身不带任何频道，两个文件都不存在时列表为空，面板会提示去配置页添加。

## 节目单

频道名能对上公开的 XMLTV 节目单时，面板左列会显示当前节目、剩余时间和下一档，每天自动更新一次；
对不上的频道只显示一句占位文案，不影响播放。

## 排查

播放异常时可以在 `MainActivity.kt` 的 companion object 里打开 `DEBUG_SHOW_VIDEO_INFO`，
直播页左下角会列出页面上每个视频的地址和播放状态；其余开关（UA、资源拦截、脚本缓存等）也在同一处，
每个常量上都有注释。手机上也能在配置页的「开发者调试」里临时打开同样的几个开关。

日志统一用 `InWeb` 标签：

```bash
adb logcat -s InWeb
```
