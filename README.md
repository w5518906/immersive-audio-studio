# 沉浸式音频工作室 Immersive Audio Studio

在浏览器里完成「音轨分离 + 空间音频混音」的单文件工具。无需安装、无需后端，音频全程在本地处理，不会上传。

[English summary](#english-summary)

## 功能

- **音轨分离**：导入一首歌，自动拆成人声、鼓、贝斯、吉他/其他四条音轨（四轨相加等于原曲）。
- **逐轨控制**：每条音轨有波形、静音、独奏、音量，并可单独导出 WAV。
- **空间声场**：每条音轨是独立的 HRTF 声源，在俯视图里拖动即可摆位。三种模式：立体声、双耳空间、360° 环绕。
- **导出混音**：按当前静音/独奏/音量/位置离线渲染为 16-bit WAV。
- **可插拔模型**：通过 `window.externalSeparator` 接入 Demucs 等神经网络模型，见 [docs/EXTERNAL_SEPARATOR.md](docs/EXTERNAL_SEPARATOR.md)。

## 快速开始

直接用现代浏览器（Chrome / Edge / Firefox / Safari）打开 `index.html`，点击「导入音频」。建议佩戴耳机。

也可以本地起一个静态服务：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

### 部署到 GitHub Pages

仓库 Settings → Pages → Source 选 `main` 分支、根目录 `/`，保存后即可通过 `https://<用户名>.github.io/<仓库名>/` 访问。

## 重要说明与局限

- 内置分离算法是**传统信号处理（STFT 频谱掩码），不是神经网络**。人声与中置乐器（如吉他）会有串音，质量低于 Demucs 等模型。原理见 [docs/ALGORITHM.md](docs/ALGORITHM.md)。
- 单次最多处理 **4 分钟**音频；处理在主线程分块进行，长曲目需要等待数十秒。
- 「吉他」没有独立识别，归入「吉他 / 其他」。
- 空间化时每条音轨会被降为单声道声源再做 HRTF，立体声宽度会损失；「立体声」模式不做此处理。
- 导出的是双耳 WAV，**不是**经过认证的 Dolby Atmos / ADM 多声道母带。
- 360° 环绕的旋转只在播放时动态呈现，导出时音轨停在当前位置。

## 文件结构

```
index.html              应用本体（HTML + CSS + JS，单文件）
docs/ALGORITHM.md       分离算法说明
docs/EXTERNAL_SEPARATOR.md  接入外部模型的接口说明
CHANGELOG.md            版本记录
CONTRIBUTING.md         贡献指南
LICENSE                 MIT
```

## 浏览器兼容

需要 Web Audio API（`PannerNode` HRTF、`OfflineAudioContext`）。已知依赖 `positionX/Y/Z` AudioParam 的现代浏览器。

## 许可证

MIT，详见 [LICENSE](LICENSE)。

## English summary

A single-file, fully client-side web app that splits a song into vocals / drums / bass / guitar & other using a DSP spectral-masking approach (not a neural network), then lets you place each stem in a 3D HRTF sound field and export the mix as WAV. Open `index.html` in a modern browser. A hook, `window.externalSeparator`, lets you plug in a real model such as Demucs. Limits: 4 minutes max, audible bleed between vocals and centered instruments, binaural WAV export only (no Dolby Atmos).
