# MPMV · MusicPlayerMV

**封面 + 一首歌 + 一段歌词 → 一个能直接发的播放器视频。** 一个离线网页，打开就能从打轴做到导出，不装软件、不上传音频。

![版本](https://img.shields.io/badge/版本-11.15.1-2f6fed)
![大小](https://img.shields.io/badge/单文件-约%207%20MB-1f8f4e)
![隐私](https://img.shields.io/badge/隐私-音频不出本机-2ec4b6)
![运行](https://img.shields.io/badge/运行-纯离线-ff9f1c)

> 同步维护于 [GitCode](https://gitcode.com/LLLAAAAA/MPMV) 与 [GitHub](https://github.com/RevolutionLA-Bot/MPMV)，两边内容保持一致，欢迎在任一平台提 Issue / PR。

![导出](https://img.shields.io/badge/导出-720P%20%7C%201080P%20%7C%202K-e63946)

![浏览器](https://img.shields.io/badge/浏览器-Chrome%20%7C%20Edge%2094%2B-f4b400)
![单文件](https://img.shields.io/badge/单文件-7.0_MB-8a5cf5)
![平台](https://img.shields.io/badge/平台-全平台-6c757d)
![许可](https://img.shields.io/badge/许可-MIT-3bd16f)

| 竖版 1080×1920 | 横版 1920×1080 |
|:-:|:-:|
| <img src="screenshots/portrait.jpg" width="240"> | <img src="screenshots/landscape.jpg" width="460"> |

<img src="screenshots/app-ui.jpg" width="560">

## 三步

1. **[下载 MPMV.html](https://gitcode.com/LLLAAAAA/MPMV/blob/main/MPMV.html)**（点右上角「下载」，约 7 MB，下载后本地打开），双击用 Chrome / Edge 打开
2. 拖入**封面**和 **MP3**，粘上歌词
3. 点「时间轴」边听边按空格打点 → 「应用到播放器」→ 导出 MP4

```bash
git clone https://gitcode.com/LLLAAAAA/MPMV.git
```

## 有什么

- **歌词打轴不用换软件**：波形可视化，空格打点，← → 前后 2 秒，⌫ 撤销，0.5× 慢放；时间点可手改或一键均分，打完直接应用，也能顺手导出 LRC
- **歌词区一眼看清**：当前行高亮，上方留 2~3 行、下方留 3 行，越远越淡，边缘自然淡出
- **画面有质感**：黑胶唱片随播放旋转、从封面右侧探出，封面倒影、玻璃扫光、流动光影、随机流星、光斑涟漪
- **收藏红心**：已收藏实心红带光晕，未收藏描边
- **导出规格齐全**：720P / 1080P / 2K，横版 16:9 与竖版 9:16，MP4 / MOV，WebCodecs 硬件编码
- **所见即所得**：预览和导出跑同一套渲染，逐帧一致，不会「预览好看、导出变样」
- **工程自动保存**：歌词、打点、参数存在本机，关掉再打开还在

## 版本与下载地址

产物文件名固定为 `MPMV.html`，**不带版本号** —— 这样第 24 行那个下载链接写一次就永远有效，
分享到博客或聊天里的地址也不会在下次发版后变成 404 或悄悄指向旧文件。

版本号只出现在两个地方：顶部徽章与页面内（「关于」里）。发版时改这两处即可，链接不用动。

## 兼容性

Chrome / Edge 94+ 最佳；旧版 Chromium 自动退回兼容录制（慢一些）；Firefox 部分功能受限；**Safari 不支持音频编码，导出的片子会没声音**。

## 常见问题

**导出没有声音？** 换 Chrome 或 Edge，Safari 缺 WebCodecs 音频编码能力。

**2K 导出有点久？** 正常，2K 像素量是 1080P 的 1.8 倍，且逐帧实时渲染。

**歌词和歌声对不上？** 回「时间轴」重打一遍，或先用「自动均分」排一版再微调。

## 反馈

用着不顺手、发现 bug、想要某个效果，都欢迎到 [Issues](https://gitcode.com/LLLAAAAA/MPMV/issues) 提。

## 找得到我 / Find me

刘昂（RevolutionLA）—— 做本地优先的 AI 工具、开源硬件和昇腾部署。这个项目在 [GitHub](https://github.com/RevolutionLA-Bot/MPMV) 与 [GitCode](https://gitcode.com/LLLAAAAA/MPMV) 同步维护。

[GitHub 主页](https://github.com/RevolutionLA-Bot) · [GitCode 主页](https://gitcode.com/LLLAAAAA) · [个人站](https://revolutionla-bot.github.io/) · 公众号《理工男的内心骄傲》

有问题请开 Issue；想聊聊合作，欢迎邮件 [liuang0307@foxmail.com](mailto:liuang0307@foxmail.com)。

## 许可

[MIT](LICENSE) · Copyright (c) 2026 MPMV
