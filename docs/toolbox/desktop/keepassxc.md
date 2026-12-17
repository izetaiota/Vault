---
title: KeePassXC
description: 跨平台开源密码管理器，数据本地加密存储，支持浏览器填充、TOTP 与 SSH Agent
---

# KeePassXC

[KeePassXC](https://keepassxc.org/) 是免费开源（GPLv3）的跨平台密码管理器，Windows / macOS / Linux 全平台原生支持。所有数据以加密文件形式保存在本地，无云端、无广告、无订阅，数据库格式兼容 KeePass 2.x（kdbx）。

## 核心功能

- AES / ChaCha20 加密的本地数据库，密钥可搭配密钥文件或 YubiKey 挑战响应
- KeePassXC-Browser 浏览器扩展自动填充，支持 passkey
- 内置 TOTP 两步验证码生成器，一条条目管理密码 + 动态口令
- SSH Agent 集成，用数据库中的密钥代替明文私钥文件
- 全局自动输入（Auto-Type）、密码生成器与强度评估
- 多数据库合并、远程同步配合外部工具（网盘 / Syncthing 自由组合）

## 使用提示

- 官方刻意不做云同步：把 kdbx 文件放进网盘或用 Syncthing 自己同步即可
- 浏览器填充需另装 KeePassXC-Browser 扩展，并在数据库设置中开启对应站点授权
- 2.8.0 起迁移到 Qt6，Windows 有原生 ARM64 构建；老系统注意版本要求
- 记住主密码是最后一道防线，务必足够强并做好数据库备份

## 参考链接

- [官网](https://keepassxc.org/)
- [下载页](https://keepassxc.org/download/)
- [KeePassXC-Browser 扩展](https://keepassxc.org/download/#browser)
