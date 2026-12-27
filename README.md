<p align="center"><img src="icon.png" width="88" alt="流光视界应用图标"></p>
<h1 align="center">流光视界 · Lumina</h1>
<p align="center">电视直播、电影剧集和家里的片库，都在一个 Android 播放器里。</p>

<!-- 发布约定：每个 GitHub 正式版都以 LuminaVision.apk 上传签名通用包。发布后从下方固定链接下载并核对 SHA-256。 -->
<p align="center">
  <a href="https://github.com/TomShen-simple/LuminaVision/releases/latest/download/LuminaVision.apk"><strong>下载 Android 正式版</strong></a>　·
  <a href="https://github.com/TomShen-simple/LuminaVision/releases/latest">更新说明</a>　·
  <a href="https://github.com/TomShen-simple/LuminaVision/releases">历史版本</a>　·
  <a href="https://github.com/TomShen-simple/LuminaVision/issues">反馈问题</a>　·
  <a href="#捐赠支持">捐赠支持</a>
</p>

流光视界是一款为手机、平板、电视和车机设计的播放器。你可以导入常看的电视频道，打开手机里的视频，也可以连上家里的 Emby 或 NAS，把收藏的电影和剧集放在一起看。

打开首页，昨天没看完的那一集在「继续观看」里，常看的电视台就在下面。点左上角的片库名，可以从在线影视切到自己的家庭影院。日常播放不用注册流光账号。

<p align="center">
  <img src="screenshots/channels.png" width="31%" alt="手机直播页，按分组浏览频道和当前节目">
  <img src="screenshots/history.png" width="31%" alt="观看记录，显示剧集进度、最近频道和家庭影院播放记录">
  <img src="screenshots/settings.png" width="31%" alt="设置页，管理媒体服务器、直播源和播放偏好">
</p>
<p align="center"><sub>直播频道　·　观看记录　·　播放设置<br>截图由应用界面渲染，使用演示数据。实际节目和片单取决于所连接的来源。</sub></p>

## 看电视，先看看这会儿在播什么

有节目单的频道，卡片上会显示当前节目、播出进度和下一档的时间。长按卡片就能收藏，下次不用在几百个频道里从头翻。只记得节目名，也能搜到正在播它的频道。

手机横过来，右手边就能换台。电视上用遥控器上下键切换，想看看晚上的安排，直接在播放画面里打开节目单。

![横屏播放：当前节目、播放进度、下一档节目和换台按钮](screenshots/player.png)

有自己的直播源，可以在「我的 → 直播源」添加 M3U 订阅、导入本地列表，或连接 Xtream。订阅可以定时刷新。节目单跟频道对不上时，也可以单独填写 EPG 地址。

## 追剧，或者翻翻自己的收藏

想好看哪部，直接搜片名。还没想好，就从海报墙里挑。点开详情可以看简介、选季、选集，再选播放来源。追到一半换设备，在两台设备上登录同一个流光账号，开启「跨设备继续观看」，就能同步最近的观看进度。

**已经有 Emby？** 在「我的 → 服务器」添加服务器，登录后从首页左上角选择片库。用 Emby 看外语片时，还可以在播放器里搜索和下载字幕，具体取决于服务器的字幕配置和账号权限。

**只有一台 NAS 或电脑？** 电影放在共享文件夹里也能看。局域网共享可以用 SMB，已有 WebDAV 或 FTP 服务的，填入地址和访问凭据即可。无需为了播放几个文件再搭一套媒体库。

## 播放时用得上的小功能

- **倍速和定位**　长按画面临时用 2 倍速，松手恢复。看大文件时想快点跳过去，或是想仔细回看某个镜头，可以在「播放设置 → 进度定位方式」里选「极速关键帧」或「精准帧级」，默认由播放器自动判断。
- **音轨和字幕**　原声、配音可以在播放中切换。字幕出得太早或太晚，可以单独调时间。常看外语片，可以把中文设为优先字幕。
- **小窗和后台播放**　回消息时把视频收进小窗，只想听声音时可以开启后台播放。小窗方式取决于设备支持和系统权限。
- **片头片尾和定时关闭**　有片头片尾标记的剧集可以自动跳过。睡前想再看一集，定时关闭选「播完本集」就好。

## 换到大屏上

电视上可以从首页进入「沉浸模式」。影视、直播和片库都排在顶部，拿着遥控器就能来回切换。车机宽屏则把分组放在左边，右边留给频道和节目，一屏能多看几个台。

![车机横屏布局：左侧选择分组，右侧浏览频道和节目](screenshots/wide.png)

<details>
<summary>看看沉浸模式的开场动画</summary>

![流星沿着光环划过，点亮流光视界标志](intro.webp)

</details>

## 安装与更新

支持 Android 7.0 及以上的 ARM 手机、平板、电视和车机。请在停车后使用车机观看视频。

- **手机和平板**　[下载正式版 LuminaVision.apk](https://github.com/TomShen-simple/LuminaVision/releases/latest/download/LuminaVision.apk)，打开文件安装。
- **电视和车机**　可以先在电脑上下载同一个安装包，再通过 U 盘或设备自带的文件传输功能安装。
- **更新**　在「我的 → 检查更新」获取新版，也可以从本页下载覆盖安装，无需先卸载。

## 捐赠支持

如果流光视界让你和家里人看电视方便了一点，欢迎请我喝杯咖啡。谢谢你的支持。

捐赠完全自愿，不解锁额外功能。也可以在应用的「设置 → 关于 → 捐赠支持」找到同一张收款码。

<p align="center">
  <a href="alipay.jpg"><img src="alipay.jpg" width="234" alt="支付宝捐赠收款码，收款方为狼牙土豆花"></a><br>
  <sub>支付宝扫码 · 请核对收款方「狼牙土豆花」</sub>
</p>

## 遇到问题

欢迎在 [Issues](https://github.com/TomShen-simple/LuminaVision/issues) 留言。请带上设备型号、Android 版本、应用版本和复现步骤。如果是播放问题，请说明在哪个页面打开、有没有声音、小窗和全屏表现是否相同。

提交前请遮住账号、密码、订阅地址和访问令牌。

这里提供安装包、更新记录和问题反馈，应用源码不公开。请只播放你有权访问的内容。
