# 归巢 · 微信文件管家 — 公开更新源

本仓库**只发布二进制和自动更新清单**，不包含源码。

- 最新版本：见 [Releases](https://github.com/jf7peng/WeixinFileManager-releases/releases)
- 更新清单：`update_manifest.json`（客户端默认读取 raw 地址）
- 客户端：归巢 v1.3.2 起内置本更新源；默认只手动检查，在「设置 → 软件更新」中开启后才会启动自动检查。
- 文件校验：manifest 内含 SHA-256；客户端下载后校验，失败不会安装。

## 说明

- 本仓库没有源码、构建脚本或任何密钥；
- 只上传 `GuiChao_v<版本>.exe`、绿色版 zip 和 `update_manifest.json`；
- 私有源码仓库：https://github.com/jf7peng/WeixinFileManager
- 更新源固定地址：
  `https://raw.githubusercontent.com/jf7peng/WeixinFileManager-releases/main/update_manifest.json`
