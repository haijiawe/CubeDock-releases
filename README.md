# CubeDock Releases

CubeDock 方块坞是面向 Minecraft Java 版的桌面端实例管理与开发者工具（Windows）。

本仓库是 **公开发布产物仓库**，不包含源码（源码仓库保持私有）。这里只托管编译后的安装包、更新清单、校验文件和签名元数据。

## 下载安装

- 最新版本：https://github.com/haijiawe/CubeDock-releases/releases/latest
- 当前 Release：https://github.com/haijiawe/CubeDock-releases/releases/tag/v1.0.0
- 安装包：`CubeDock_1.0.0_x64-setup.exe`

安装包使用 HAIJIAWE 本机自签名代码签名。其他电脑默认不信任该证书，首次安装前可先导入 Release 中的 `cubedock-codesign.cer` 公钥证书（不要信任来源不明的证书）。

## 自动更新

在 CubeDock 的「设置 → 更新与回退」中填写更新清单地址：

https://github.com/haijiawe/CubeDock-releases/releases/latest/download/latest.json

客户端会下载同目录的 `latest.json.sig` 并用内置 Ed25519 公钥验签，再按清单里的 SHA-256 校验安装包。

## 校验文件

每个 Release 包含：

- `CubeDock_<version>_x64-setup.exe`：Windows 安装包
- `latest.json` / `latest.json.sig`：最新更新清单与签名
- `SHA256SUMS.txt`：产物 SHA-256
- `signing-info.json`：代码签名元数据（不含私钥）
- `cubedock-codesign.cer`：HAIJIAWE 公钥证书