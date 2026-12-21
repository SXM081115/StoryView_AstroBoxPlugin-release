# 方舟剧情 · 档案终端

[![方舟剧情](media/cover.jpg)](media/cover.jpg)

在 AstroBox 中搜索《明日方舟》剧情，按段或整章选取，再批量发送到手环和手表。需要支持 API Level 4 的 AstroBox，以及已安装「方舟剧情」阅读器的 Vela 设备。

**[下载插件 v0.3.1](https://raw.githubusercontent.com/SXM081115/StoryView_AstroBoxPlugin-release/refs/heads/main/dist/StoryView-v4.abp)**　·　**[下载剧情资源包（夸克网盘）](https://pan.quark.cn/s/b6c8198f2568)**　·　[文件校验值](SHA256SUMS)

**升级提示**　0.3.1 已移除对新版持久化存储接口的依赖，支持旧版 AstroBox API Level 4。从 0.3.0 升级后，请重新导入需要的 `.bin` 文件。已发送到手环或手表的章节无需重发。

## 选择资源包

打开分享中的「方舟剧情」文件夹，任选一个 `.bin` 文件下载到手机。四个分包按完整章节划分，可以单独使用，也可按任意顺序逐个导入。只读主线时选第 1 包即可。

| 文件 | 大小 | 剧情段 | 收录范围 |
| --- | ---: | ---: | --- |
| StoryView-1.bin | 14.62 MiB | 698 | 主线 EP00 至 EP17，支线至 NL《长夜临光》 |
| StoryView-2.bin | 14.10 MiB | 421 | 支线 BI《风雪过境》至 BP《生路》 |
| StoryView-3.bin | 14.41 MiB | 317 | 支线 AS《太阳甩在身后》至 PA《人们，我们》 |
| StoryView-4.bin | 14.20 MiB | 339 | 支线 TD《泡影苍霆》起，含故事集、集成战略、生息演算、四月辑录和特殊剧情 |

## 导入与下发

1. 在 AstroBox 中安装插件，打开「剧情资源包」。点「查看目录」可以预览各包的章节。点「夸克下载」打开分享页。
2. 下载后回到插件，点「导入资源包」选择一个 `.bin` 文件，无需解压或合并。校验通过后点「进入书库」。以后可以通过「资源包管理」添加其他分包。
3. 在「剧情目录」搜索标题或关卡，也可点「批量下发」选取整章。点击已选数量核对段落和总大小。
4. 在穿戴端的「方舟剧情」打开「接收章节」，在手机上确认目标设备后点「下发已选」。每段保存成功后自动发送下一段。中断时可在同一插件会话内重发剩余段落。

## 界面预览

下图使用项目的插件界面和穿戴端阅读器预览，设备连接与传输进度为模拟数据。

| 腕上阅读 | 资源包 | 搜索 | 整章选择 | 核对已选 |
| --- | --- | --- | --- | --- |
| ![阅读](media/previews/01-reading.jpg) | ![导入](media/previews/02-resources.jpg) | ![搜索](media/previews/03-search.jpg) | ![批量下发](media/previews/04-batch.jpg) | ![清单](media/previews/05-review.jpg) |
| 传输进度 | 剧情选项 | 章节管理 | 续读 | 自动播放 |
| ![进度](media/previews/06-transfer.jpg) | ![选项](media/previews/07-choice.jpg) | ![管理](media/previews/08-chapters.jpg) | ![续读](media/previews/09-resume.jpg) | ![自动播放](media/previews/10-playback.jpg) |

## 权限与存储

插件使用 `device` 获取可选设备，使用 `register_interconnect_recv` 和 `interconnect` 与阅读器通信。资源包在本地校验，副本保存在插件安装目录。请保留下载的原文件，更新或重装插件后可能需要重新导入。插件不向外部服务器上传剧情、设备信息或阅读记录。只有用户点击下载按钮时才会通过系统打开夸克分享页。

本仓库只发布 AstroBox 插件及展示图片。配套 Vela 阅读器包名为 `com.sxm.arknights.storyview`，需另行安装。剧情与游戏美术资料来自[PRTS 剧情一览](https://prts.wiki/w/剧情一览)及其引用的素材，相关内容归原权利人所有。本项目为非官方阅读工具。
