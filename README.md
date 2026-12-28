# 细品离线语音包 · Sip offline speech models

**中文** · [English](#english)

在支持 NeuTTS 的 [Sip 细品](https://sip.qiaomu.ai/) 版本中，打开朗读设置，选择 **NeuTTS Mini 1 → 下载并启用**。语音包可匿名下载，安装后在设备上生成声音。浏览器扩展通过配对的桌面应用朗读。

[下载 Mini 1 语音包](https://github.com/joeseesun/sip-models/releases/download/neutts-2.0.1/NeuTTS-Mini-1.sipvoice) · [校验文件](SHA256SUMS) · [反馈问题](https://github.com/joeseesun/sip-models/issues)

- 手动安装时，请在支持导入的版本中选择原始 .sipvoice 文件。无需解压。安装时建议预留 200 MB。
- 文件大小为 94,998,216 字节。请按下方命令核对 SHA-256。校验失败请重新下载。
- 语音包仅包含数据。需配合内置对应运行库的客户端。具体可用性取决于应用版本、CPU 和操作系统。

模型来自 Neuphonic 的 [NeuTTS Mini 1](https://huggingface.co/neuphonic/neutts-mini-1)。使用 [NeuTTS 2.0.1](https://github.com/neuphonic/neutts/tree/508ae30ef672c0c523365d1671fbbd29851ada4d) 的语言数据和预设音色。Sip 将原始 Q8_0 主模型、解码器和资源按固定顺序打包。请遵守 [NeuTTS Open License v1.1](NeuTTS-LICENSE.txt)，特别是第 4、5 节的分发与商业使用条件。包内保留第三方许可和音色来源。

## English

In a compatible [Sip](https://sip.qiaomu.ai/) build, select **NeuTTS Mini 1** in the speech settings and choose **Download and enable**. No account is required. Speech runs locally after installation. Browser extensions use the paired desktop app.

[Download Mini 1](https://github.com/joeseesun/sip-models/releases/download/neutts-2.0.1/NeuTTS-Mini-1.sipvoice) · [Checksums](SHA256SUMS) · [Report an issue](https://github.com/joeseesun/sip-models/issues)

For manual import, verify the file and select the original .sipvoice file in a compatible client. Allow about 200 MB of free space. This data package requires a supported CPU and the native runtime shipped with the app.

Sip packages the original Neuphonic Mini 1 Q8_0 backbone, decoder, stock voices and language data. The [NeuTTS Open License v1.1](NeuTTS-LICENSE.txt) includes redistribution and commercial-use conditions in sections 4 and 5. The archive includes the upstream notices, third-party licenses and voice credits.

## SHA-256

```sh
shasum -a 256 NeuTTS-Mini-1.sipvoice
```

```text
554a5b363beb5c7937691e5645939b93d84c1a37a0e50a91a8d0cbe3e8db802c
```
