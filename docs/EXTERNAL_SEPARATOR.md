# 接入外部分离模型

页面在分离前检查 `window.externalSeparator`，存在则用它替代内置 DSP。

```js
window.externalSeparator = async (audioBuffer, onProgress) => {
  // audioBuffer: 解码后的 AudioBuffer（原始采样率）
  // onProgress(p, text): p 为 0~1，text 为进度文字
  onProgress(0.1, '加载模型');
  // ... 运行 Demucs / Open-Unmix（例如 onnxruntime-web）
  return {
    vocals: [leftFloat32Array, rightFloat32Array],
    drums:  [leftFloat32Array, rightFloat32Array],
    bass:   [leftFloat32Array, rightFloat32Array],
    other:  [leftFloat32Array, rightFloat32Array]
  };
};
```

要求：

- 四个键必须齐全，每项是两个等长的 `Float32Array`，采样率与输入 `audioBuffer` 一致。
- 若模型有独立的吉他轨，可在 `index.html` 的 `DEFS` 数组里新增一项，并在返回值中提供对应键；其余界面会自动适配，但内置 DSP 路径固定为四轨。
- 请在 `index.html` 加载之前，或在用户导入音频之前定义该函数。
- 模型权重需要从你自己托管的地址加载，请注意跨域（CORS）。
