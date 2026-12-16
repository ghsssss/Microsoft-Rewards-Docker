# 安装与使用

[总览](../README.md) · [Control API](control-api.md)

## 目录

- [快速安装](#本地安装)：本地 Node.js、[Nix](#nix) 或 [Docker](#docker)。
- [账号配置与登录会话](#账号与会话)。
- [配置示例](#配置示例)与[设置参考](#设置参考)。
- [命令](#命令)与[更新/故障排查](#更新与故障排查)。

## 本地安装

1. 安装 **Node.js 24+**。
2. 解压源码 ZIP，或克隆项目：

```bash
git clone --branch v5 https://github.com/TheNetsky/Microsoft-Rewards-Script.git
cd Microsoft-Rewards-Script
```

3. 把 `env.example` 复制为 `.env` 并填入你的账号。
4. 安装依赖、Chromium 和编译后的运行时：

```bash
npm ci
npm run install:browser
npm run build
node dist/config/ConfigSync.js sync --patch
```

5. 编辑 `config.json`；有需要可以参考[配置示例](#配置示例)。
6. 启动脚本：

```bash
npm start
```

- 配置同步会在配置缺失时创建配置，或补上缺失的默认值；已有值保持不变。
- 手动安装时也可以把 `config.example.json` 重命名为 `config.json`。它只是模板，可以不存在。
- Linux 依赖安装：`npx patchright install --with-deps chromium`。
- 可见浏览器需要图形桌面。没有显示器的 Linux 会以无头模式运行。

### Nix

启用 Nix flakes，然后在项目目录下运行命令。

1. 把 `env.example` 复制为 `.env` 并添加账号。
2. 保留已有的 `config.json`，或使用下面的[配置示例](#配置示例)。
3. 运行启动器；无需单独安装 Node.js。

| 命令                                                                    | 启动内容                       |
| ----------------------------------------------------------------------- | ------------------------------ |
| `bash scripts/nix/run.sh`                                               | Rewards 脚本，使用配置的模式。 |
| `bash scripts/nix/run.sh api`                                           | Control API。                  |
| `bash scripts/nix/run.sh manual-login user@example.com --platform both` | 交互式登录。                   |

启动器会安装固定版本的依赖和 Chromium，然后构建。它会在 Linux 上提供 Chromium 所需的库；macOS 使用原生运行时。

## Docker

1. 把 `env.example` 复制为 `.env` 并添加账号。
2. 编辑 `compose.yaml` 中已有的服务。
3. 启动：

```bash
docker compose up -d --build
docker compose logs -f
```

| Compose `environment` 中的选项 | 示例               | 含义                                       |
| ------------------------------ | ------------------ | ------------------------------------------ |
| `TZ`                           | `Europe/Amsterdam` | 定时任务时区。                             |
| `CRON_SCHEDULE`                | `0 7 * * *`        | 每天 07:00 运行。                          |
| `RUN_ON_START`                 | `false`            | 容器启动时立即运行。                       |
| `SKIP_RANDOM_SLEEP`            | `false`            | 为 true 时跳过定时任务前的随机延迟。       |
| `MIN_SLEEP_MINUTES`            | `5`（默认）        | 定时任务最小延迟。                         |
| `MAX_SLEEP_MINUTES`            | `50`（默认）       | 定时任务最大延迟。                         |
| `STUCK_PROCESS_TIMEOUT_HOURS`  | `8`（默认）        | 已有进程的超时时间。                       |
| `CONFIG_REWARDS_MODE`          | `browser`          | Rewards 任务传输方式：`browser` 或 `api`。 |
| `API_MODE`                     | `true`             | 与定时任务一起启用 Control API。           |
| `CONFIG_AUTO_SYNC`             | `true`             | 启动时补上缺失的配置默认值。               |

- Docker 在两种 rewards 模式下都以无头方式运行。
- 设置位于**宿主机的 `config/config.json`**。
- 首次启动会根据内置默认值创建该文件。
- 如需复用本地配置，请在启动前把它放到 `config/config.json`。
- 保留提供的 `config`、`sessions` 和 `diagnostics` 卷挂载。
- 已保存的定时会覆盖 `CRON_SCHEDULE`；见 [API 定时](control-api.md#scheduling)。
- 若只需通过 API 手动运行，请禁用已保存的定时、设置 `RUN_ON_START=false` 并清空 `CRON_SCHEDULE`。

用 [Docker API 配置](control-api.md#docker)连接面板。

要使用已发布的 v5 镜像，把服务的 `build:` 块替换为 `image:`：

```yaml
image: ghcr.io/thenetsky/microsoft-rewards-script:5
```

然后运行 `docker compose pull` 和 `docker compose up -d`。建议固定到具体的 `5.x.y` 版本。

## 账号与会话

在 `.env` 里为每个账号添加一组带编号的配置块：

```dotenv
ACCOUNT_1_EMAIL=user@example.com
# 无密码/Authenticator 登录时省略密码。
#ACCOUNT_1_PASSWORD=your-password
ACCOUNT_1_LANG_CODE=en
ACCOUNT_1_GEO_LOCALE=NL

ACCOUNT_2_EMAIL=another@example.com
#ACCOUNT_2_PASSWORD=another-password
```

- 依次用 `ACCOUNT_3_*`、`ACCOUNT_4_*` 等继续添加。
- 编号可以跳过。
- 账号按编号顺序执行；`clusters` 控制并发数。
- 请妥善保管 `.env` 和已保存的会话。

### 账号选项

把 `N` 替换为账号编号。

| 环境变量                             | 默认值  | 用途                                   |
| ------------------------------------ | ------- | -------------------------------------- |
| `ACCOUNT_N_EMAIL`                    | 必填    | Microsoft 账号邮箱。                   |
| `ACCOUNT_N_PASSWORD`                 | 空      | 密码；无密码登录时可省略。             |
| `ACCOUNT_N_TOTP_SECRET`              | 未设置  | 使用 Authenticator 时的 TOTP 密钥。    |
| `ACCOUNT_N_RECOVERY_EMAIL`           | 空      | 支持的验证流程所用的辅助邮箱。         |
| `ACCOUNT_N_LANG_CODE`                | `en`    | 浏览器语言；例如 `nl`、`en`、`pt-BR`。 |
| `ACCOUNT_N_GEO_LOCALE`               | `auto`  | 账号所在国家；例如 `NL`、`US`。        |
| `ACCOUNT_N_SAVE_FINGERPRINT_DESKTOP` | `true`  | 复用已保存的桌面浏览器身份。           |
| `ACCOUNT_N_SAVE_FINGERPRINT_MOBILE`  | `true`  | 复用已保存的移动端浏览器身份。         |
| `ACCOUNT_N_PROXY_URL`                | 空      | 浏览器代理 URL。                       |
| `ACCOUNT_N_PROXY_PORT`               | `0`     | 需要时单独指定代理端口。               |
| `ACCOUNT_N_PROXY_USERNAME`           | 空      | HTTP/HTTPS 代理用户名。                |
| `ACCOUNT_N_PROXY_PASSWORD`           | 空      | HTTP/HTTPS 代理密码。                  |
| `ACCOUNT_N_PROXY_HTTP`               | `false` | 同时对支持的 HTTP 请求使用代理。       |

- `auto` 会在可用时缓存 Microsoft 资料中的国家。
- 浏览器语言适用于新标签页、弹窗和手动会话；网站语言设置可能优先。
- 搜索词语言是另一回事：`useAccountLocale=true` 时根据账号国家推导。
- 浏览器提供 rewards 运行时时区；Docker 定时使用 `TZ`。
- 支持 HTTP、HTTPS 和无需认证的 SOCKS 代理。

### 只登录、不执行奖励任务

**通过 API：** 为所有账号或某个编号[重新生成会话](control-api.md#regenerate-sessions)。

**在图形桌面上：**

```bash
npm run manual-login -- user@example.com --platform both --fresh
```

1. 在每个浏览器中完成登录。
2. 等待保存会话的提示。
3. 校验后浏览器会自动关闭。

| 选项                 | 行为                              |
| -------------------- | --------------------------------- |
| `--platform desktop` | 仅桌面端会话。                    |
| `--platform mobile`  | 仅移动端会话；manual-login 默认。 |
| `--platform both`    | 两种会话，逐个进行。              |
| `--fresh`            | 登录时忽略已保存的 cookie。       |

- 校验失败或取消会保留已有的会话。
- 自动运行会复用兼容的会话，必要时重新登录。
- API 模式的浏览器会在执行奖励任务前关闭。
- 后台 API/Docker 任务无法通过 stdin 提示输入邮箱验证码；这种情况请使用手动登录。
- 删除会话前请先停止正在运行的任务。

## 配置示例

把列出的值复制到 `config.json` 中对应字段。其他设置和嵌套对象中的同级字段请保留。

对于新的 `config.json`，一个片段就可以作为整个起始文件。缺失的设置会使用内置默认值。

### 浏览器模式，顺序执行会话

```json
{
    "rewardsMode": "browser",
    "headless": false,
    "clusters": 1,
    "searchSettings": {
        "parallelSearching": false,
        "maxSearchOnBingAttempts": 3
    }
}
```

### API 模式，顺序执行会话

```json
{
    "rewardsMode": "api",
    "headless": true,
    "clusters": 1,
    "searchSettings": {
        "parallelSearching": false,
        "maxSearchOnBingAttempts": 3
    }
}
```

### 仅活动

禁用常规搜索、奖励搜索、Bing 探索搜索 worker、视觉搜索和可选的搜索实验。

```json
{
    "workers": {
        "doDailySet": true,
        "doClaimBonusPoints": true,
        "doMorePromotions": true,
        "doPunchCards": true,
        "doAppPromotions": true,
        "doDailyCheckIn": true,
        "doReadToEarn": true,
        "doDesktopSearch": false,
        "doMobileSearch": false,
        "doBonusSearches": false,
        "doActivateSearchPerk": false,
        "doVisualSearch": false
    },
    "activities": {
        "searchOnBing": false
    },
    "experimental": {
        "edgeBrowsing": false,
        "browserSearchApiReport": false
    }
}
```

### 更长的间隔

可与任一 rewards 模式组合使用。

```json
{
    "accountDelay": { "min": "2min", "max": "5min" },
    "taskDelay": { "min": "30sec", "max": "1min" },
    "searchSettings": {
        "searchDelay": { "min": "45sec", "max": "90sec" },
        "readDelay": { "min": "30sec", "max": "1min" }
    }
}
```

## 设置参考

下面的默认值来自内置配置。Environment 列表示可在 `.env` 或 Compose `environment:` 中覆盖。

- 编辑 `config.json`；改动在**下一次运行**生效。
- 时长接受 `"30sec"` 这样的字符串，或以毫秒为单位的数字。
- 延迟的 `max` 必须不小于 `min`。
- 缺失/无效的设置会回退并给出警告；格式错误的 JSON 必须修正。

### 常规

| 设置项                      | 默认值        | 用途                                          | 环境变量覆盖                                            |
| --------------------------- | ------------- | --------------------------------------------- | ------------------------------------------------------- |
| `rewardsMode`               | `"browser"`   | 渲染控件，或用 `"api"` 通过 HTTP 执行任务。   | `CONFIG_REWARDS_MODE`                                   |
| `sessionPath`               | `"sessions"`  | 会话保存目录。                                | -                                                       |
| `headless`                  | `false`       | 隐藏浏览器窗口。                              | `CONFIG_HEADLESS`                                       |
| `clusters`                  | `1`           | 并发账号数；正整数。                          | `CONFIG_CLUSTERS`                                       |
| `accountDelay`              | `1min–3min`   | 顺序执行账号之间的间隔。                      | `CONFIG_ACCOUNT_DELAY_MIN` / `CONFIG_ACCOUNT_DELAY_MAX` |
| `taskDelay`                 | `15sec–30sec` | 各个奖励任务之间的间隔。                      | `CONFIG_TASK_DELAY_MIN` / `CONFIG_TASK_DELAY_MAX`       |
| `globalTimeout`             | `"30sec"`     | 浏览器操作和账号数据请求的预算。              | `CONFIG_GLOBAL_TIMEOUT`                                 |
| `ensureStreakProtection`    | `true`        | 开启可用的连续签到保障。                      | `CONFIG_ENSURE_STREAK_PROTECTION`                       |
| `autoClaimPunchcardRewards` | `false`       | 自动领取已完成的打卡奖励。                    | `CONFIG_AUTO_CLAIM_PUNCHCARD_REWARDS`                   |
| `continueOnBotWarning`      | `false`       | 出现明确的 Microsoft 机器人警告后仍允许继续。 | `CONFIG_CONTINUE_ON_BOT_WARNING`                        |
| `skipNonPointTasks`         | `true`        | 跳过不显示积分的活动。                        | `CONFIG_SKIP_NON_POINT_TASKS`                           |
| `searchOnBingLocalQueries`  | `false`       | 使用内置的 Bing 探索搜索词。                  | `CONFIG_SEARCH_ON_BING_LOCAL`                           |
| `debugLogs`                 | `false`       | 输出额外诊断信息。                            | `CONFIG_DEBUG_LOGS`                                     |
| `errorDiagnostics`          | `false`       | 保存可用的脱敏诊断信息。                      | `CONFIG_ERROR_DIAGNOSTICS`                              |

两种模式下，每个账号都通过 API 检查一次连续签到保障。如果无法开启或校验（包括没有剩余保障天数），会记录警告并继续执行其他任务。

**任务节奏**

- 每日任务的每一项都有独立的 `taskDelay`。
- 该间隔也适用于促销活动、打卡步骤和应用任务。
- 失败的任务仍会保持间隔；跳过的任务不会新增间隔。
- 桌面端/移动端并行工作各自保持独立的节奏。
- 把两个延迟边界都设为 `0` 可禁用任务间隔。
- 搜索和文章阅读使用下面各自的延迟。

### Workers

这些字段位于 `workers` 内。启用的 worker 会在账号支持时运行。

| Worker                 | 默认值  | 活动                   | 环境变量覆盖                         |
| ---------------------- | ------- | ---------------------- | ------------------------------------ |
| `doDailySet`           | `true`  | 每日任务项。           | `CONFIG_WORKER_DAILY_SET`            |
| `doMorePromotions`     | `true`  | 额外促销活动。         | `CONFIG_WORKER_MORE_PROMOTIONS`      |
| `doPunchCards`         | `true`  | 打卡任务步骤。         | `CONFIG_WORKER_PUNCH_CARDS`          |
| `doClaimBonusPoints`   | `true`  | 领取可用的奖励积分。   | `CONFIG_WORKER_CLAIM_BONUS_POINTS`   |
| `doAppPromotions`      | `true`  | 应用平台促销活动。     | `CONFIG_WORKER_APP_PROMOTIONS`       |
| `doDailyCheckIn`       | `true`  | 每日签到。             | `CONFIG_WORKER_DAILY_CHECKIN`        |
| `doReadToEarn`         | `true`  | 阅读赚钱文章。         | `CONFIG_WORKER_READ_TO_EARN`         |
| `doDesktopSearch`      | `true`  | 桌面端搜索额度。       | `CONFIG_WORKER_DESKTOP_SEARCH`       |
| `doMobileSearch`       | `true`  | 移动端搜索额度。       | `CONFIG_WORKER_MOBILE_SEARCH`        |
| `doBonusSearches`      | `false` | 奖励搜索活动。         | `CONFIG_WORKER_BONUS_SEARCHES`       |
| `doActivateSearchPerk` | `true`  | 搜索加成激活。         | `CONFIG_WORKER_ACTIVATE_SEARCH_PERK` |
| `doVisualSearch`       | `false` | 视觉搜索连续签到活动。 | `CONFIG_WORKER_VISUAL_SEARCH`        |

每日签到在每个账号的阅读赚钱之前运行一次。重新检查签到/促销状态会跳过已完成的签到（重启后同样如此）；完成情况通过刷新后的状态或余额验证。只有在已知可领取积分为正时才提交领取。浏览器卡片会依次尝试 flyout、`/earn` 和 `/dashboard` 回退；仍无法明确匹配的控件会保持不动。

`activities` 内：

| 设置项         | 默认值 | 控制对象        | 环境变量覆盖                     |
| -------------- | ------ | --------------- | -------------------------------- |
| `urlReward`    | `true` | 网址奖励活动。  | `CONFIG_ACTIVITY_URL_REWARD`     |
| `searchOnBing` | `true` | Bing 探索活动。 | `CONFIG_ACTIVITY_SEARCH_ON_BING` |

### 搜索设置

这些字段位于 `searchSettings` 内。

| 设置项                    | 默认值                                               | 用途                                        | 环境变量覆盖                                                    |
| ------------------------- | ---------------------------------------------------- | ------------------------------------------- | --------------------------------------------------------------- |
| `parallelSearching`       | `true`                                               | 桌面端和移动端工作并行。                    | `CONFIG_SEARCH_PARALLEL`                                        |
| `searchDelay`             | `30sec–1min`                                         | 搜索之间的间隔。                            | `CONFIG_SEARCH_DELAY_MIN` / `CONFIG_SEARCH_DELAY_MAX`           |
| `readDelay`               | `30sec–1min`                                         | 文章阅读间隔。                              | `CONFIG_SEARCH_READ_DELAY_MIN` / `CONFIG_SEARCH_READ_DELAY_MAX` |
| `maxSearchOnBingAttempts` | `3`                                                  | 每个活动的探索搜索次数；正整数。            | `CONFIG_SEARCH_ON_BING_MAX_ATTEMPTS`                            |
| `maxBonusSearches`        | `110`                                                | 奖励搜索上限；`0` 表示禁用，最大 `1000`。   | `CONFIG_SEARCH_MAX_BONUS_SEARCHES`                              |
| `runOnZeroPoints`         | `false`                                              | 没有搜索积分时仍允许有限次搜索。            | `CONFIG_SEARCH_RUN_ON_ZERO_POINTS`                              |
| `clusterSearch`           | `true`                                               | 为每个话题加入相关 Bing 建议。              | `CONFIG_SEARCH_CLUSTER`                                         |
| `useAccountLocale`        | `true`                                               | 优先使用根据账号国家推导的搜索词语言/地区。 | `CONFIG_SEARCH_USE_ACCOUNT_LOCALE`                              |
| `queryEngines`            | `["google", "local", "wikipedia", "rss.googleNews"]` | 话题来源；至少一个。                        | `CONFIG_SEARCH_QUERY_ENGINES`                                   |
| `scrollRandomResults`     | `false`                                              | 浏览器模式下可选的结果页滚动。              | `CONFIG_SEARCH_SCROLL_RANDOM`                                   |
| `clickRandomResults`      | `false`                                              | 浏览器模式下可选的结果访问。                | `CONFIG_SEARCH_CLICK_RANDOM`                                    |
| `searchResultVisitTime`   | `"10sec"`                                            | 可选结果访问的停留时间。                    | `CONFIG_SEARCH_VISIT_TIME`                                      |

**搜索行为**

- 探索搜索的预算在 flyout、earn 和移动端各阶段共享；失败也计入。
- 下一个账号运行时预算重置。
- 浏览器模式的常规/奖励搜索提交，每条搜索词最多尝试五次。
- 浏览器每 **4 次搜索**检查一次积分，最后再检查一次。
- 崩溃的 Bing 标签页会在同一会话中替换。
- 崩溃的可选结果访问会关闭弹窗并产生警告。
- 浏览器点击使用 Ghostclick；滚动使用共享的鼠标滚轮例程。
- 操作控件前会处理同意提示；被阻挡的同意提示会使任务保持未完成。

### 搜索词来源

| 值                                    | 话题                                                  |
| ------------------------------------- | ----------------------------------------------------- |
| `google`                              | Google 趋势话题。                                     |
| `local`                               | 内置的[本地搜索词](../src/data/search-queries.json)。 |
| `wikipedia`                           | Wikipedia 话题来源。                                  |
| `wikirandom`                          | 随机 Wikipedia 话题。                                 |
| `hackernews`                          | Hacker News 话题。                                    |
| `reddit`                              | Reddit 话题。                                         |
| `rss`                                 | 地区性 Google 订阅源和配置的 RSS 订阅源。             |
| `rss.googleTrends` / `rss.googleNews` | 地区性 Google 趋势/新闻。                             |
| `rss.bbc`                             | 所有已配置的 BBC 订阅源。                             |
| `rss.bbc.technology`                  | 单个指定订阅源。                                      |

RSS 选择器遵循 `rss`、`rss.<site>` 或 `rss.<site>.<feed>` 格式；见[订阅源列表](../src/constants/rssFeeds.ts)。

- `useAccountLocale=false` 使用英语/美国的搜索词偏好。
- 某个来源可能返回其他语言，或语言元数据未知。
- 常规搜索日志会显示所选搜索词的语言和来源。
- 调试日志会额外显示父话题和来源 URL。

```text
[SEARCH-BING] Searching | search=1 | query="alexander zverev" | language=nl | source=rss.googleTrends | progressCheckEvery=4
```

### 实验功能与代理

实验字段位于 `experimental` 内；默认全部为 `false`。

| 设置项                   | 行为                                                                     | 环境变量覆盖                                    |
| ------------------------ | ------------------------------------------------------------------------ | ----------------------------------------------- |
| `blockMedia`             | 阻止浏览器的图片/视频/音频请求。                                         | `CONFIG_EXPERIMENTAL_BLOCK_MEDIA`               |
| `edgeBrowsing`           | 在任一 rewards 模式下运行后台 Edge API worker。                          | `CONFIG_EXPERIMENTAL_EDGE_BROWSING`             |
| `browserSearchApiReport` | 检查当天的 Bing 搜索连续签到；未确认完成时发送一次桌面端 API 搜索/上报。 | `CONFIG_EXPERIMENTAL_BROWSER_SEARCH_API_REPORT` |

- 上报在桌面端搜索阶段之后运行，包括额度已满或桌面搜索 worker 被禁用的情况。
- 重新检查 Bing 搜索连续签到会跳过当天已完成的签到（重启后同样如此）；否则最多发送一次请求。校验不会重复提交。
- 已取消/延期的账号会直接停止，不再执行更多工作。
- API rewards 模式忽略此实验功能。

`proxy` 内：

| 设置项                    | 默认值  | 用途                                | 环境变量覆盖                             |
| ------------------------- | ------- | ----------------------------------- | ---------------------------------------- |
| `queryEngine`             | `true`  | 对支持的话题来源请求使用账号代理。  | `CONFIG_PROXY_QUERY_ENGINE`              |
| `ignoreCertificateErrors` | `false` | 对刻意配置的拦截代理禁用 TLS 校验。 | `CONFIG_PROXY_IGNORE_CERTIFICATE_ERRORS` |

### 日志与通知

已完成的 Bing 搜索、每日任务、Edge 浏览、Bing 应用和视觉搜索连续签到会生成绿色完成日志。当 Rewards 提供周期天数时，消息会包含 `streak=4/7`（已完成天数 / 总天数）。同一完成状态不会在每次快照轮询时重复输出；每个账号运行时日志会重置。浏览器模式会在关闭活动浏览器前刷新连续签到状态。不可用或未完成的签到不会记录为已完成。

| 结果          | 含义                               |
| ------------- | ---------------------------------- |
| `confirmed`   | 已完成已验证；到账积分可能仍未知。 |
| `unconfirmed` | 无法确认预期的工作。               |
| `failed`      | 操作失败。                         |
| `skipped`     | 已完成、不可用、已禁用或不适用。   |

- 绿色日志显示已确认完成或已验证的到账。
- 阅读赚钱会显示每笔已验证的到账；待确认检查仅为提示信息。
- 缺少积分证据时显示 `unknown`，不会猜测奖励数额。
- API 会区分未完成的工作与不可用/不适用的活动。
- rewards 打开的弹窗、结果访问和 MSN 阅读会按每次点击清理。
- 诊断信息保存在 `diagnostics/` 下；分享前请先检查。

**日志过滤器**

控制台输出使用 `consoleLogFilter`，通知使用 `webhook.webhookLogFilter`。

| 字段            | 取值或示例                                           |
| --------------- | ---------------------------------------------------- |
| `enabled`       | 默认 `false`；`true` 启用过滤器。                    |
| `mode`          | `"whitelist"` 保留匹配项；`"blacklist"` 移除匹配项。 |
| `levels`        | `["info", "warn", "error"]`；也支持 `"debug"`。      |
| `keywords`      | `["Finished account"]`                               |
| `regexPatterns` | `["SEARCH-.*"]`                                      |

任一级别、关键词或正则规则匹配即算命中。控制台输出 debug 仍需要 `debugLogs=true` 或 `-dev`。

- 控制台过滤器覆盖项：`CONFIG_LOG_FILTER_ENABLED`、`CONFIG_LOG_FILTER_MODE`、`CONFIG_LOG_FILTER_LEVELS`、`CONFIG_LOG_FILTER_KEYWORDS`。
- Webhook 过滤器覆盖项：`CONFIG_WEBHOOK_LOG_FILTER_ENABLED`、`CONFIG_WEBHOOK_LOG_FILTER_MODE`、`CONFIG_WEBHOOK_LOG_FILTER_LEVELS`、`CONFIG_WEBHOOK_LOG_FILTER_KEYWORDS`。
- `regexPatterns` 请写在 JSON 里。

**通知服务**

每个服务都在 `webhook` 下配置。

环境变量名使用 `CONFIG_DISCORD_*`、`CONFIG_TELEGRAM_*` 或 `CONFIG_NTFY_*`；见下面的示例。

| 服务       | 启用并配置                      | 可选字段                                      |
| ---------- | ------------------------------- | --------------------------------------------- |
| `discord`  | `enabled`、`url`                | -                                             |
| `telegram` | `enabled`、`botToken`、`chatId` | -                                             |
| `ntfy`     | `enabled`、`url`                | `topic`、`token`、`title`、`tags`、`priority` |

- 所有服务默认关闭。
- ntfy 默认值：标题 `Microsoft-Rewards-Script`，标签 `["bot", "notify"]`，优先级 `3`（范围 `1–5`）。
- 技术性 debug 输出不会推送到通知 webhook。

Discord 配置示例：

```json
{
    "webhook": {
        "discord": {
            "enabled": true,
            "url": "https://discord.com/api/webhooks/WEBHOOK_ID/WEBHOOK_TOKEN"
        }
    }
}
```

对应的 Discord 环境变量配置：

```dotenv
CONFIG_DISCORD_ENABLED=true
CONFIG_DISCORD_URL=https://discord.com/api/webhooks/WEBHOOK_ID/WEBHOOK_TOKEN
```

其他通知示例：

```dotenv
CONFIG_TELEGRAM_ENABLED=true
CONFIG_TELEGRAM_BOTTOKEN=your-bot-token
CONFIG_TELEGRAM_CHATID=your-chat-id

CONFIG_NTFY_ENABLED=true
CONFIG_NTFY_URL=https://ntfy.sh
CONFIG_NTFY_TOPIC=your-topic
```

### 环境变量覆盖

`.env` 或进程环境中的 `CONFIG_*` 值会覆盖 JSON 设置。

```dotenv
CONFIG_REWARDS_MODE=browser
CONFIG_GLOBAL_TIMEOUT=60sec
CONFIG_TASK_DELAY_MIN=15sec
CONFIG_TASK_DELAY_MAX=30sec
CONFIG_SEARCH_ON_BING_MAX_ATTEMPTS=3
CONFIG_SEARCH_PARALLEL=false
CONFIG_SEARCH_QUERY_ENGINES=google,local,wikipedia,rss.googleNews
```

- 数组使用逗号分隔的值。
- 自动运行时，`FORCE_HEADLESS=true` 强制隐藏浏览器。
- 正则过滤器请写在 JSON 里。
- Compose 的 `environment:` 值优先于 `env_file` 中的值。
- 修改账号/环境变量后请重启 API；环境变量变更需要重建 Docker 容器。
- API 配置写入不能覆盖生效中的 `CONFIG_*` 值。

列出所有支持的覆盖项：

```bash
node dist/config/ConfigEnvOverrides.js list
node dist/config/ConfigEnvOverrides.js list --format env
```

## 命令

| 命令                                                          | 用途                                  |
| ------------------------------------------------------------- | ------------------------------------- |
| `npm start`                                                   | 运行一次编译后的脚本。                |
| `npm run ts-start`                                            | 直接从 TypeScript 运行。              |
| `npm run dev`                                                 | TypeScript 运行并开启 debug 日志。    |
| `npm run api`                                                 | 启动 Control API。                    |
| `npm run dev:api`                                             | 构建并启动 API。                      |
| `npm run manual-login -- user@example.com --platform both`    | 只创建会话，不执行任务。              |
| `npm run open-session -- user@example.com --platform desktop` | 查看已保存的会话。                    |
| `npm run clear-sessions -- list`                              | 列出已保存的会话。                    |
| `npm run clear-sessions -- email user@example.com`            | 删除某个账号的会话。                  |
| `npm run clear-sessions -- all`                               | 删除所有已保存的会话。                |
| `npm run clear-diagnostics`                                   | 删除已保存的诊断信息。                |
| `npm run kill-chrome-win`                                     | Windows：关闭内置 Chromium 的进程。   |
| `npm run install:browser`                                     | 安装匹配版本的 Chromium。             |
| `npm run build`                                               | 编译并复制运行时资源。                |
| `npm run pre-build`                                           | 安装锁定版本的依赖和匹配的 Chromium。 |
| `npm run create-docker`                                       | 构建 Docker 镜像。                    |
| `npm run check`                                               | 构建、API 类型检查、lint 和格式检查。 |
| `npm run check:api`                                           | 对 API JavaScript 做类型检查。        |
| `npm run lint` / `npm run lint:fix`                           | 检查/修复代码风格。                   |
| `npm run format:check` / `npm run format`                     | 检查/应用格式化。                     |

## 更新与故障排查

1. 保留 `.env`、`config.json`、`config/` 和 `sessions/`。
2. 替换源文件。
3. 重新安装并构建：

```bash
npm ci
npm run install:browser
npm run build
node dist/config/ConfigSync.js sync --patch
```

4. 重启脚本/API。Docker 使用 `docker compose up -d --build`。

配置同步使用内置默认值，打补丁时会备份已有配置。

| 问题                    | 下一步                                                  |
| ----------------------- | ------------------------------------------------------- |
| Chromium 可执行文件缺失 | 运行 `npm run install:browser`。                        |
| 登录需要交互            | 用 `manual-login` 创建会话。                            |
| 已保存的登录失效        | 删除该账号的会话，然后重新登录。                        |
| 任务不可用              | 查看其类别/原因；不可用的跳过仅作提示。                 |
| 任务保持未完成          | 检查原因和日志；仅请求成功并不能确认完成。              |
| 页面/请求超时           | 增大 `globalTimeout`；必要时开启 debug 日志。           |
| 渲染进程反复崩溃        | 检查宿主机内存和容器限制；搜索标签页会自动恢复。        |
| API/面板无法连接        | 检查 [API 指南](control-api.md)中的主机、端口和 token。 |
