# AnimeSTRM

个人媒体库管理中间件：把网盘与追番资源整理成 STRM，Emby 直接刮削播放。

**为什么不直接把网盘挂载给 Emby 刮？** 刮削是高频批量请求，一轮扫库对网盘发几百上千次请求，115 / 夸克的风控轻则限速、重则封号。STRM 刮的是本地小文件、零网盘请求，只有真正点播放时才取一次流——刮削随便刷，账号不受影响。

## 功能一览

- **追番订阅**：订阅更新自动入库生成 STRM，Emby 联动通知，播放解析。
- **网盘库转存**：115 / 夸克 / 阿里云盘分享转存入库，字幕与伴生文件（nfo、海报）落盘。
- **网盘库订阅追剧**：每日自动检查分享新集，只转存新增；分享失效可换绑续订，完结自动停订。
- **网盘同步**：115 / 夸克 / 阿里云盘整夹绑定同步，定时调度、增量/全量双模式，改名与删除跟随。
- **PanSou 网盘搜索**：聚合搜索网盘分享，点选直接转存入库；标题可 AI 翻译。
- **AI 助手连接**：MCP 工具暴露主要功能，可让 AI 助手代为操作。

## 界面预览

![插件中心](https://anistrm.vjujike.top/docs/screenshots/plugins.jpg)

![发现](https://anistrm.vjujike.top/docs/screenshots/discover.jpg)

![网盘同步](https://anistrm.vjujike.top/docs/screenshots/cloud-sync.jpg)

![动漫探索](https://anistrm.vjujike.top/docs/screenshots/anime.jpg)

## 版本

免费版 / 专业版 / 旗舰版分档，区别见[功能与版本对比](https://anistrm.vjujike.top/docs/guide/editions)。发行记录见[发行说明](https://anistrm.vjujike.top/docs/install/changelog)。

**官网与文档**：[点此链接](https://anistrm.vjujike.top/docs/)

**用 AI 部署**：把 [SKILL.md](https://raw.githubusercontent.com/remiliyaScarlet/anime-strm/main/SKILL.md) 的链接交给你的 AI 助手（Muse、Codex、WorkBuddy 等），它会按技能帮你完成部署与首次设置；凭据始终由你自己在面板里填写。

**购买授权**：[点此链接](https://anistrm.vjujike.top/buy)

## 反馈问题

本仓库用于产品介绍与问题反馈（Issues），不含源代码。使用问题请先看[文档](https://anistrm.vjujike.top/docs/)与[排障 FAQ](https://anistrm.vjujike.top/docs/faq/)。

请通过 [Issues](../../issues) 提交 Bug 或功能建议，模板会引导您填齐版本号、复现步骤与日志。**请勿在 Issue 中贴面板密码、网盘 Cookie / 令牌、授权码等敏感信息**，截图前请遮挡。

购买、激活、退款问题请发邮件并附订单号，不要在 Issue 里公开订单信息。

