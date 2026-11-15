# MPMV · MusicPlayerMV

**封面 + 一首歌 + 一段歌词 → 一个能直接发的播放器视频。** 一个离线网页，打开就能从打轴做到导出，不装软件、不上传音频。

![版本](https://img.shields.io/badge/版本-11.15.0-2f6fed)
![许可](https://img.shields.io/badge/许可-MIT-3bd16f)
![单文件](https://img.shields.io/badge/单文件-7.0_MB-8a5cf5)
![离线](https://img.shields.io/badge/运行-纯离线-ff9f1c)
![隐私](https://img.shields.io/badge/隐私-音频不出本机-2ec4b6)
![导出](https://img.shields.io/badge/导出-720P%20%7C%201080P%20%7C%202K-e63946)
![浏览器](https://img.shields.io/badge/浏览器-Chrome%20%7C%20Edge%2094%2B-f4b400)
![平台](https://img.shields.io/badge/平台-Windows%20%7C%20macOS%20%7C%20Linux-6c757d)

| 竖版 1080×1920 | 横版 1920×1080 |
|:-:|:-:|
| <img src="https://gitcode.com/LLLAAAAA/MPMV/blob/main/screenshots/portrait.jpg?raw=true" width="240"> | <img src="https://gitcode.com/LLLAAAAA/MPMV/blob/main/screenshots/landscape.jpg?raw=true" width="460"> |

<img src="https://gitcode.com/LLLAAAAA/MPMV/blob/main/screenshots/app-ui.jpg?raw=true" width="560">

## 三步

1. **[下载 MPMV-11.15.0.html](https://gitcode.com/LLLAAAAA/MPMV/blob/main/MPMV-11.15.0.html)**（点右上角「下载」），双击用 Chrome / Edge 打开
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

## 兼容性

Chrome / Edge 94+ 最佳；旧版 Chromium 自动退回兼容录制（慢一些）；Firefox 部分功能受限；**Safari 不支持音频编码，导出的片子会没声音**。

## 常见问题

**导出没有声音？** 换 Chrome 或 Edge，Safari 缺 WebCodecs 音频编码能力。

**2K 导出有点久？** 正常，2K 像素量是 1080P 的 1.8 倍，且逐帧实时渲染。

**歌词和歌声对不上？** 回「时间轴」重打一遍，或先用「自动均分」排一版再微调。

## 反馈

用着不顺手、发现 bug、想要某个效果，都欢迎到 [Issues](https://gitcode.com/LLLAAAAA/MPMV/issues) 提。

## 许可

[MIT](LICENSE) · Copyright (c) 2026 MPMV
