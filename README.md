# TextRelay Windows 客户端

[下载最新客户端](https://github.com/MidiAug/TextRelay-releases/releases/latest)。首次从 ZIP 解压运行 TextRelay.exe；已安装 3.0+ 可直接点击“检查更新／更新并重启”，已有配对保留。

v4.0 采用纯二进制长轮询协议、Windows CNG 硬件加速 AES-256-GCM + HKDF 端到端加密、双向自动择优压缩（RawDeflate / Windows LZMS）、远端右键双投递（桌面 transfer.txt / 剪贴板）及全新高 DPI 状态托盘图标。

正文上限 256 KiB；服务器只暂存有时限的密文，密钥与解密重组留在客户端。GitHub 只分发通用程序，不中转剪贴板。
