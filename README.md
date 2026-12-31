# TextRelay Windows 客户端

[下载最新客户端](https://github.com/MidiAug/TextRelay-releases/releases/latest)。首次从 ZIP 解压运行 TextRelay.exe；已安装 3.0+ 可直接点击“检查更新／更新并重启”，已有配对保留。

v4.8 采用纯二进制长轮询协议与 v5 4px 高密单轮视觉光通道（帧内 RS(255,239) + 帧间 MDS RS 擦除码，接收端兼容 v4；个人端采用 DXGI 事件驱动零拷贝监测），Windows CNG 硬件加速 AES-256-GCM + HKDF 端到端加密，双向自动择优压缩（RawDeflate / Windows LZMS）。

纯文本上限 64 MiB；视觉模式支持任意二进制文件、多选文件/文件夹自动打 zip 及剪贴板截图传输（单次上限 38 MiB 且自动校验安全播放时效，按原文件名落盘且同名自动编号）。服务器只暂存有时限的密文，密钥与解密重组留在客户端。GitHub 只分发通用程序，不中转剪贴板。
