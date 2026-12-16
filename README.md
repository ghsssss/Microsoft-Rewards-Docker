# Microsoft Rewards Script

> **国内适配分支（CN-Region Patch）**，基于 [TheNetsky/Microsoft-Rewards-Script](https://github.com/TheNetsky/Microsoft-Rewards-Script) v5.0.0。
> 修复国内网络下 cn.bing.com 302 重定向导致搜索积分丢失、GitHub/Playwright/apt/npm 全链路镜像加速等 11 个部署问题，详见 [修复记录.md](修复记录.md)。

[![Validate](https://github.com/TheNetsky/Microsoft-Rewards-Script/actions/workflows/validate.yml/badge.svg?branch=v5)](https://github.com/TheNetsky/Microsoft-Rewards-Script/actions/workflows/validate.yml)
![Version](https://img.shields.io/github/package-json/v/TheNetsky/Microsoft-Rewards-Script/v5)
![Node.js](https://img.shields.io/badge/node-%3E%3D24-green)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)
[![Donate](https://img.shields.io/badge/Donate-Ko--fi-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/thenetsky)

支持 API 与浏览器两种模式的 Microsoft Rewards 自动脚本，可保存登录会话、管理多账号、执行本地化搜索，并提供可选的 Control API。

## 功能

- 每日任务、促销活动、打卡任务与积分领取。
- 桌面端/移动端搜索、Bing 探索、每日签到与阅读赚钱。
- 可选的视觉搜索与后台 Edge 浏览。
- 连续签到进度、基于 API 的连续签到保障与已验证的积分上报。
- 定时运行、账号筛选、会话保存，以及 Discord/Telegram/ntfy 通知。
- Control API：实时事件、持久化历史、打卡进度与活动积分观测。

具体活动因账号和地区而异。本分支基于 v5；更早的版本仍在 [v3](https://github.com/TheNetsky/Microsoft-Rewards-Script/tree/v3) 和 [v4](https://github.com/TheNetsky/Microsoft-Rewards-Script/tree/v4) 分支上。

## 安装

需要 Node.js 24 或更高版本。

```sh
npm ci
npm run install:browser
npm run build
cp env.example .env
cp config.example.json config.json
```

在 Linux 上，用 `npx patchright install --with-deps chromium` 安装 Chromium 的系统依赖。
在 Windows 上，用文件资源管理器或 PowerShell 的 `Copy-Item` 复制示例文件。

在 `.env` 里设置 `ACCOUNT_1_EMAIL` 和相应的登录配置，然后运行：

```sh
npm start
```

每个账号添加一组带编号的账号配置块。无密码账号可以留空密码。支持的字段见 [env.example](env.example)。

## 模式与设置

运行前先编辑 [config.json](config.example.json)。

| 设置项                             | 用途                                         |
| ---------------------------------- | -------------------------------------------- |
| `rewardsMode: "browser"`           | 通过渲染卡片和 GhostCursor 完成网页活动      |
| `rewardsMode: "api"`               | 保存登录会话、关闭浏览器后使用 HTTP 执行     |
| `searchSettings.parallelSearching` | 启用后桌面端和移动端搜索可并行执行           |
| `workers`                          | 启用或禁用单个任务                           |
| `taskDelay`                        | 活动之间的延迟                               |
| `searchSettings.searchDelay`       | 搜索之间的延迟                               |
| `searchSettings.useAccountLocale`  | 根据账号所在国家选择搜索词                   |
| `ensureStreakProtection`           | 两种模式下都通过 HTTP 开启并校验连续签到保障 |
| `experimental`                     | 可选功能，默认关闭                           |

## 会话

在桌面端用可见浏览器手动登录：

```sh
npm run manual-login -- user@example.com --platform both
npm run open-session -- --help
```

会话保存在 `sessionPath` 下。请妥善保管 `.env`、本地配置、会话数据库和诊断文件，不要外泄。

## Docker

根据 `env.example` 创建 `.env`，然后检查 [compose.yaml](compose.yaml) 里的时区与定时设置。

```sh
docker compose up -d --build
docker compose logs -f
```

Docker 将配置持久化在 `./config`，会话在 `./sessions`，可选的错误截图在 `./diagnostics`。需要时它会根据默认值创建 `config/config.json`。`RUN_ON_START` 控制首次运行，`CRON_SCHEDULE` 设置初始定时。通过 Control API 修改的定时会保存在 `config/schedule.json`。

## 许可证

[GPL-3.0-or-later](LICENSE)。
