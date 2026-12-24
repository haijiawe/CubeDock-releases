# CubeDock Releases

CubeDock 方块坞是面向 Minecraft Java 版的桌面端实例管理与开发者工具（Windows）。

> **当前发布为测试版（beta），不是正式稳定版本。** 目前仅在 Windows x64 本机完成实测，并使用 HAIJIAWE 本机自签名证书。

本仓库是 **公开发布产物仓库**，不包含源码（源码仓库保持私有）。这里只托管编译后的安装包、更新主程序、更新清单、校验文件和签名元数据。

## 下载安装

- 最新测试版：https://github.com/haijiawe/CubeDock-releases/releases/latest
- 当前测试版 Release：https://github.com/haijiawe/CubeDock-releases/releases/tag/v1.0.1
- 全新安装包：`CubeDock_1.0.1_x64-setup.exe`
- 更新用自包含主程序：`CubeDock_1.0.1_x64.exe`

安装包使用 HAIJIAWE 本机自签名代码签名。其他电脑默认不信任该证书，首次安装前可先导入 Release 中的 `cubedock-codesign.cer` 公钥证书（不要信任来源不明的证书）。

> 2026-12-25 修复前下载的早期 v1.0.0 安装包无法应用内更新到 1.0.1，请重新下载当前 v1.0.0 安装包或直接安装 1.0.1。

## 自动更新（测试版）

在 CubeDock 的「设置 → 更新与回退」中填写更新清单地址：

https://github.com/haijiawe/CubeDock-releases/releases/latest/download/latest.json

当前清单标注：`version: 1.0.1`、`channel: beta`。客户端会下载同目录的 `latest.json.sig` 并用内置 Ed25519 公钥验签，再按清单里的 SHA-256 校验更新主程序。

## 校验文件

每个 Release 包含：

- `CubeDock_<version>_x64-setup.exe`：Windows 安装包（首次安装 / 覆盖安装）
- `CubeDock_<version>_x64.exe`：已签名自包含更新主程序
- `latest.json` / `latest.json.sig`：最新更新清单与签名
- `SHA256SUMS.txt`：产物 SHA-256
- `signing-info.json`：代码签名元数据（不含私钥）
- `cubedock-codesign.cer`：HAIJIAWE 公钥证书

## 测试边界

- 已实测：Windows x64 本机公网 1.0.0 → 1.0.1 更新、1.0.1 → 1.0.0 手动回退、安装 / 卸载回归、签名校验、全工作区 Rust 测试 1356 项、前端 617 项测试。
- 未覆盖：macOS / Linux、其他电脑上的真实分发、商业受信任代码签名、全部第三方服务线上环境。