# Control API

[总览](../README.md) · [安装与设置](usage.md)

Control API 一次管理一个 rewards 运行任务或会话生成任务。面板通过 HTTP 连接；前端是独立项目。

## 目录

- [启动](#启动-api)：本地服务或 [Docker](#docker)。
- [认证与选项](#认证与服务选项)。
- [请求示例](#请求示例)与[全部端点](#端点)。
- [运行控制](#运行控制)与[登录会话生成](#重新生成会话)。
- [配置](#配置)与[定时](#定时)。
- [面板数据](#面板数据)、[实时事件](#实时事件)与[错误](#错误与限制)。

> [!NOTE]
> `rewardsMode=api` 决定奖励任务如何执行。Control API 是独立的服务，两种 rewards 模式都能配合。

## 启动 API

先完成[本地安装](usage.md#本地安装)，然后生成 token：

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

把 token 加入 `.env`：

```dotenv
API_TOKEN=replace-with-generated-token
API_HOST=127.0.0.1
API_PORT=3010
```

启动服务：

```bash
npm run api
```

- 本地启动的 API 只等待请求；不会启动 rewards 运行或定时任务。
- `rewardsMode` 仍决定执行 `browser` 还是 `api` 任务。
- Nix：`bash scripts/nix/run.sh api`。
- 构建并启动：`npm run dev:api`。
- CLI 选项：`--host`、`--port`、`--token`；见 `npm run api -- --help`。

### Docker

编辑 `compose.yaml` 中已有的服务；保留它的卷和 `env_file`。

```yaml
environment:
    API_MODE: 'true'
    API_TOKEN: '${API_TOKEN}'
    RUN_ON_START: 'false'
    CRON_SCHEDULE: ''
    # 只启用你需要的写入能力：
    # API_ALLOW_CONFIG_WRITE: 'true'
    # API_ALLOW_SCHEDULE_WRITE: 'true'
ports:
    - '127.0.0.1:3010:3010'
```

```bash
docker compose up -d --build
```

- 宿主机面板地址：`http://127.0.0.1:3010`。
- 同一 Compose 网络中的面板后端：`http://microsoft-rewards-script:3010`。
- 在面板里配置相同的 token。
- Docker 在容器内监听 `0.0.0.0`；上面的映射只暴露宿主机回环地址。
- Compose 的 `stop_grace_period` 应大于配置的 API 停止超时。
- `API_MODE` 不会禁用定时。若只手动运行，请禁用已保存的定时。

## 认证与服务选项

发送以下任一请求头：

```text
Authorization: Bearer YOUR_TOKEN
X-API-Key: YOUR_TOKEN
```

- 配置 token 后，所有应用端点都受保护。
- 远程/非回环绑定必须有 token。
- 没有 token 时，只接受受信任的回环主机和配置的本地来源。
- CORS 预检 `OPTIONS` 不需要 token。
- 浏览器 EventSource 只能在 `/events` 上使用 `?token=`。
- 跨机器访问请使用受信任的 HTTPS 反向代理。

在 `.env` 或 Compose 中设置服务选项后，重启/重建服务。

| 变量                       | 默认值                                          | 用途                                       |
| -------------------------- | ----------------------------------------------- | ------------------------------------------ |
| `API_HOST`                 | 本地 `127.0.0.1`；Docker `0.0.0.0`              | 监听地址。                                 |
| `API_PORT`                 | `3010`                                          | 监听端口，`1–65535`。                      |
| `API_TOKEN`                | 未设置                                          | 共享 token。                               |
| `API_CORS_ORIGIN`          | 有 token 时为 `*`；否则 `http://localhost:3000` | 允许的浏览器来源。                         |
| `API_LOG_BUFFER`           | `2000`                                          | 保留的日志条数。                           |
| `API_RUN_HISTORY`          | `20`                                            | 保留的已完成运行摘要数。                   |
| `API_STOP_TIMEOUT_MS`      | `15000`                                         | 强制退出前的优雅停止预算。                 |
| `API_DIAGNOSTICS_DIR`      | 项目 `diagnostics/`                             | 诊断目录。                                 |
| `API_ALLOW_CONFIG_WRITE`   | `false`                                         | 配置写入和默认值同步。                     |
| `API_ALLOW_SCHEDULE_WRITE` | `false`                                         | 定时写入；需要 Docker cron。               |
| `API_ALLOW_CONFIG_REVEAL`  | `false`                                         | 未脱敏的配置读取；还需要 token。           |
| `API_ALLOW_ENV_OVERRIDES`  | `false`                                         | 支持的任务级环境变量覆盖。                 |
| `API_RUN_COMMAND`          | 未设置                                          | 高级：自定义 rewards 可执行文件。          |
| `API_RUN_ARGS`             | 未设置                                          | 高级：JSON 数组或空格分隔的 rewards 参数。 |

- 常规启动使用编译后的脚本；自定义启动设置只影响 rewards 运行。
- 环境变量中的 host/token 值优先于 CLI 选项。
- 显式 CLI `--port` 优先于 `API_PORT`。

## 请求示例

Bash、Git Bash 或 WSL：

```bash
API_URL='http://127.0.0.1:3010'
API_TOKEN='replace-with-your-api-token'

curl "$API_URL/health" -H "Authorization: Bearer $API_TOKEN"
curl "$API_URL/accounts" -H "Authorization: Bearer $API_TOKEN"
curl "$API_URL/status" -H "Authorization: Bearer $API_TOKEN"
```

PowerShell：

```powershell
$api = 'http://127.0.0.1:3010'
$headers = @{ Authorization = 'Bearer replace-with-your-api-token' }
Invoke-RestMethod "$api/health" -Headers $headers
Invoke-RestMethod "$api/start" -Method Post -Headers $headers -ContentType 'application/json' -Body '{}'
```

运行控制和重新生成请求返回 **202 Accepted**。

- 通过 status/events 查看完成情况。
- 响应丢失后，重复 start/restart/regenerate 前先检查 `/status`。
- 未知/省略的响应字段视为未知；请容忍新增字段。

## 端点

`GET /` 列出全部 **28 种方法/路径组合**。除非另有说明，JSON 读取返回 200；`/events` 是 SSE 流，诊断下载返回文件。

### 监控

| 方法 | 路径          | 返回                                                          |
| ---- | ------------- | ------------------------------------------------------------- |
| GET  | `/`           | 版本、认证要求和端点列表。                                    |
| GET  | `/health`     | 健康状态、进程状态和运行时间。                                |
| GET  | `/status`     | 进程状态、当前/已完成运行和 `lastExit`。                      |
| GET  | `/plan`       | 生效的执行计划和配置警告。                                    |
| GET  | `/points`     | 余额、已验证/未知的积分和账号明细。                           |
| GET  | `/logs`       | 保留的日志和游标元数据。                                      |
| GET  | `/errors`     | 错误，默认也包含警告。                                        |
| GET  | `/history`    | 持久化的已完成运行摘要。                                      |
| GET  | `/accounts`   | 账号编号、元数据和保留的统计。                                |
| GET  | `/events`     | 实时 SSE 状态、日志和退出事件。                               |
| POST | `/docker-log` | 内部 Docker 包装器日志摄取；返回 202 `{ "accepted": true }`。 |

| 读取选项                           | 默认值 / 行为                                      |
| ---------------------------------- | -------------------------------------------------- |
| `/logs?limit=200`                  | 最近若干条。                                       |
| `/logs?afterId=123&limit=200`      | 该日志 ID 之后最先匹配的若干条。                   |
| `/logs?level=info`                 | 最低严重级别：`debug`、`info`、`warn` 或 `error`。 |
| `/errors?limit=100&warnings=false` | 排除警告。                                         |
| `/history?limit=10`                | 最多到保留的历史上限。                             |
| `/events?replay=100`               | 实时更新前回放最近的日志。                         |

日志分页时，从**最后返回的日志 ID** 继续。`latestLogId` 标识整个缓冲区中最新的条目。

### 运行端点

| 方法 | 路径        | 操作                    |
| ---- | ----------- | ----------------------- |
| POST | `/start`    | 启动一次 rewards 运行。 |
| POST | `/stop`     | 停止当前任务。          |
| POST | `/restart`  | 停止并替换当前运行。    |
| POST | `/shutdown` | 停止任务并关闭 API。    |

### 设置

| 方法  | 路径           | 操作                                        |
| ----- | -------------- | ------------------------------------------- |
| GET   | `/config`      | 脱敏后的配置、revision 和 ETag。            |
| GET   | `/config/diff` | 缺失的内置默认值。                          |
| POST  | `/config/sync` | 添加缺失默认值；需要配置写入标志。          |
| PUT   | `/config`      | 替换配置，然后校验/补默认值；需要写入标志。 |
| PATCH | `/config`      | 合并配置字段；需要写入标志。                |
| GET   | `/schedule`    | 定时、后端和写入能力。                      |
| PUT   | `/schedule`    | 更新提供的定时字段；需要定时写入标志。      |
| PATCH | `/schedule`    | 更新提供的定时字段；需要定时写入标志。      |

### 会话与诊断

| 方法   | 路径                       | 操作                                      |
| ------ | -------------------------- | ----------------------------------------- |
| GET    | `/sessions`                | 会话元数据，不含 cookie/token。           |
| POST   | `/sessions/regenerate`     | 仅登录任务；不执行奖励任务。              |
| DELETE | `/sessions/:email`         | 删除该账号的桌面/移动端会话；仅在空闲时。 |
| GET    | `/diagnostics`             | 可用的诊断快照。                          |
| GET    | `/diagnostics/:name/:file` | 下载可用的诊断文件。                      |

诊断文件名：`screenshot.png`、`error.txt`、`metadata.json`、`dump.html`。

### 响应字段

| 读取           | 顶层字段                                                                                                                                                                                                                           |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/`            | `name`、`version`、`message`、`authRequired`、`stateless`、`endpoints`。                                                                                                                                                           |
| `/health`      | `ok`、`name`、`version`、`state`、`uptimeSec`、`authRequired`。                                                                                                                                                                    |
| `/status`      | `name`、`version`、`state`、`shuttingDown`、`runId`、`pid`、`startedAt`、`operation`、`command`、`lastExit`、`logCount`、`logBufferSize`、`latestLogId`、`run`。                                                                   |
| `/points`      | `state`、`operation`、`runId`、`running`、`live`、`startedAt`、`currentAccount`、`balance`、`collected`、`pointsKnown`、`completion`、`updatedAt`、`finished`、`totals`、`accountsTotal`、`accountsSeen`、`accounts`、`lastExit`。 |
| `/history`     | `runs`、`count`、`inMemoryOnly: false`。最新的运行排在前面。                                                                                                                                                                       |
| `/accounts`    | `accounts`、`count`。每个配置的账号编号一行。                                                                                                                                                                                      |
| `/logs`        | `logs`、`latestLogId`、`count`。                                                                                                                                                                                                   |
| `/errors`      | `errors`、`accountErrors`、`count`；`accountErrors` 行包含 `email` 和 `error`。                                                                                                                                                    |
| `/sessions`    | `databaseExists`、`sessions`、`count`（平台行数）、`accounts`（不同账号数）。                                                                                                                                                      |
| `/diagnostics` | `dir`、`count`、`entries`。                                                                                                                                                                                                        |

- 日志行包含 `id`、`ts`、`receivedAt`、`level`、`color`、`user`、`platform`、`title`、`message`、`source`、`parsed` 和 `raw`。结构化行可能额外有 `version`、`runId`、`consoleAllowed` 和 `data`。未解析的字段可能为 null；日志 ID 随 API 重启而重置。
- 会话行包含 `email`、`platform`、`updatedAt`、`hasStorageState`、`hasFingerprint` 和 `cookieCount`。平台为 `desktop` 或 `mobile`；无法读取的 cookie 数为 null。
- 诊断行包含 `name`、`createdAt`、`hasScreenshot`、`hasHtml`、`hasError` 和 `error`（最多 2000 字符）。下载返回文件字节。
- `/plan` 返回 `version`、`mode`、`enabledWorkers`、`appApiWorkers`、`unsupportedWorkers`、`browserRequirements`、`desktopProfile`、`pointClaims`、`edgeBrowsing`、`browserSearchApiReport`、`browserTaskOrder`、`globalTimeout`、`ignoredSettings`、`desktopSession`、`mobileSession`、`searchQuota`、`queryLocale`、`queryEngines`、`changesApply` 和 `configWarnings`。`browserRequirements` 有 `desktop` 和 `mobile` 原因数组。该计划读取生效配置；认证的额度会在运行期间产生。
- `/docker-log` 只接受受支持单行 Docker 包装器日志的 `{ "line": "..." }`。适用常规认证。它只记录日志，不启动运行。

## 运行控制

发送 JSON 对象。空请求体为 `{}`；未知的运行控制字段返回 400。

| 字段                     | 可用于               | 含义                                                   |
| ------------------------ | -------------------- | ------------------------------------------------------ |
| `accountIndex`           | 启动、重启、重新生成 | 单个配置的编号；正整数 JSON 整数。                     |
| `excludedAccountIndexes` | 启动、重启、重新生成 | 跳过配置的编号；至少保留一个账号。                     |
| `args`                   | 启动、重启           | `[]` 或 `["-dev"]`；其他标志会被拒绝。                 |
| `env`                    | 启动、重启、重新生成 | 支持的 `CONFIG_*` / `ACCOUNT_N_*` 覆盖；需要覆盖标志。 |
| `force`                  | 停止、重启、关闭     | 布尔值；默认 `false`。                                 |
| `runId`                  | 停止                 | 只停止该任务；当前运行已改变则拒绝。                   |

- 编号就是 `ACCOUNT_N_*` 中的数字，包括跳过的编号。
- 一个请求中只能使用 `accountIndex` 或 `excludedAccountIndexes`。
- 覆盖值接受字符串、数字或布尔值；null 会被忽略。
- 任意进程环境变量键会被拒绝。
- 重启会先校验替换选项，再停止当前运行。

| 成功的请求  | 响应字段                                                                                                                                  |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| 启动 / 重启 | `started: true` / `restarted: true`、`selectedAccount`、`excludedAccounts`、`runId`、`pid`、`startedAt`、`operation`、`command`、`args`。 |
| 停止        | `stopping: true`、`force`；完成是异步的。                                                                                                 |
| 关闭        | `shuttingDown: true`、`stoppingBot`；停止任务后 API 关闭。                                                                                |
| 重新生成    | `regenerating: true`、`platform`、`fresh`、`accounts`、`selectedAccount`、`excludedAccounts`，以及启动返回的任务字段。                    |

选中/排除的账号行格式为 `{ "index": 2, "email": "user@example.com" }`。
未选中单个编号时 `selectedAccount` 为 null。

**启动所有账号：**

```bash
curl "$API_URL/start" -X POST \
  -H "Authorization: Bearer $API_TOKEN" \
  -H 'Content-Type: application/json' -d '{}'
```

其他启动请求体：

```json
{ "accountIndex": 2 }
```

```json
{ "excludedAccountIndexes": [2, 4], "args": ["-dev"] }
```

**停止启动响应中标识的任务：**

```bash
curl "$API_URL/stop" -X POST \
  -H "Authorization: Bearer $API_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"runId":"RUN_ID_FROM_START","force":false}'
```

- 空闲时停止：409 `NOT_RUNNING`。
- 当前任务不同：409 `RUN_CHANGED`。
- 有任务运行时启动：409 `ALREADY_RUNNING`。
- 重启没有 `runId` 保护；它会替换当前运行。

## 重新生成会话

提前登录，不执行搜索、领取积分或启动奖励 worker。

```bash
curl "$API_URL/sessions/regenerate" -X POST \
  -H "Authorization: Bearer $API_TOKEN" \
  -H 'Content-Type: application/json' -d '{}'
```

| 字段                     | 默认值   | 选项                                            |
| ------------------------ | -------- | ----------------------------------------------- |
| `accountIndex`           | 所有账号 | 单个配置的编号。                                |
| `excludedAccountIndexes` | `[]`     | 跳过配置的编号；与 `accountIndex` 互斥。        |
| `platform`               | `"both"` | `"desktop"`、`"mobile"`、`"both"`。             |
| `fresh`                  | `true`   | 忽略已保存的 cookie；`false` 允许复用兼容会话。 |
| `env`                    | 省略     | 支持的覆盖；需要覆盖标志。                      |

单个账号的移动端会话：

```json
{ "accountIndex": 2, "platform": "mobile", "fresh": true }
```

1. 账号顺序执行，先桌面端后移动端。
2. 通过 `/logs` 或 `/events` 查看 Authenticator 确认/数字匹配。
3. 校验通过的会话会保存；每个浏览器会关闭。
4. 任务退出；用 `/status` 或 `exit` 查看结果。

- 全新登录不需要单独删除。
- 失败/取消的登录会保留已有的会话。
- 浏览器可见性遵循 `headless` 和宿主环境。
- 无头/后台任务无法接收 stdin 邮箱验证码；需要时请用[手动登录](usage.md#只登录不执行奖励任务)。
- 失败的会话会逐个报告；其余会话继续执行。
- 常规聚类和账号/任务延迟不适用于这个仅登录任务。
- rewards 运行和会话生成不能同时执行。

**进度：** `/status.run.sessionGeneration.steps` 列出每个账号/平台及其状态、时间戳和错误。状态有：`pending`、`running`、`completed`、`failed`、`cancelled`。

`sessionGeneration` 还包含 `fresh`、`platforms` 和选中的 `accounts`。每一步包含 `email`、`platform`、`status`、`startedAt`、`endedAt` 和 `error`。历史记录保留同样的进度。

**取消：** 用重新生成的 `runId` 调用 `POST /stop`；已保存的会话会保留。

**删除：** 空闲时调用 `DELETE /sessions/user%40example.com`。没有全部删除端点；不存在时返回 404 `SESSION_NOT_FOUND`。

删除成功返回 `deleted: true`、`found: true`、`removed`（会话行数）、`email` 和 `platforms`。

## 配置

启用 `API_ALLOW_CONFIG_WRITE=true` 才能写入设置。

1. 读取 `GET /config`。
2. 复制返回的 ETag，包括引号。
3. 带上 `If-Match` 对配置对象执行 PATCH。
4. 检查返回的 `warnings`；改动在下一次运行生效。

```bash
curl -i "$API_URL/config" -H "Authorization: Bearer $API_TOKEN"

curl "$API_URL/config" -X PATCH \
  -H "Authorization: Bearer $API_TOKEN" \
  -H 'Content-Type: application/json' \
  -H 'If-Match: "REVISION_HASH_FROM_GET"' \
  -d '{"taskDelay":{"min":"30sec","max":"1min"}}'
```

| 行为         | 细节                                                |
| ------------ | --------------------------------------------------- |
| PATCH        | 把提供的字段合并进已保存的设置。                    |
| PUT          | 在校验/补默认值前替换设置。                         |
| 秘密信息     | `***REDACTED***` 保留原值；空字符串清空字符串设置。 |
| 显示原值     | `?reveal=1` 仅在开启显示标志且有 token 时有效。     |
| ETag 过期    | 412；请重新加载后再保存。                           |
| 并发校验变更 | 409；重新加载并重试。                               |
| 校验警告     | 无效字段可能回退；未知字段可能被移除。              |
| 环境变量覆盖 | 生效中的 `CONFIG_*` 值仍优先。                      |

**添加缺失默认值：** `POST /config/sync`，请求体 `{}`，可带 `If-Match`。保留已有值；不读取示例配置。

| 请求                  | 响应字段                                                                                              |
| --------------------- | ----------------------------------------------------------------------------------------------------- |
| GET `/config`         | `path`、`redacted`、`config`、`revision`；ETag 头与 `revision` 一致。                                 |
| GET `/config/diff`    | `addedKeys`、`upToDate`。                                                                             |
| PUT / PATCH `/config` | `ok`、`path`、`via`、`appliesOnNextRun: true`、`warnings`、脱敏后的 `config`、`revision`；新的 ETag。 |
| POST `/config/sync`   | `addedKeys`、`patched`、`revision`、`appliesOnNextRun: true`；新的 ETag。                             |

`If-Match` 是可选的；提供返回的 ETag 可防止过期写入。同步返回变更的键列表，不含配置对象。配置载荷字段见[设置参考](usage.md#设置参考)。

## 定时

定时写入需要 **Docker cron** 和 `API_ALLOW_SCHEDULE_WRITE=true`。

```bash
curl "$API_URL/schedule" -X PATCH \
  -H "Authorization: Bearer $API_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"enabled":true,"cron":"0 7 * * *","skipIfRunning":true,"excludedAccountIndexes":[]}'
```

| 字段                     | 含义                                            |
| ------------------------ | ----------------------------------------------- |
| `enabled`                | 布尔值；`false` 表示禁用。                      |
| `cron`                   | 五段表达式；启用时必填。                        |
| `skipIfRunning`          | `true` 跳过重叠；`false` 在卡死进程超时内等待。 |
| `excludedAccountIndexes` | 要跳过的账号编号。                              |
| `timezone`               | 只读；配置定时器的 `TZ`。                       |

- PUT 和 PATCH 都只更新提供的字段。
- 改动持久化在 `config/schedule.json`；`SCHEDULE_FILE` 可以覆盖路径。
- 保存的值优先于初始 `CRON_SCHEDULE`。
- `GET /schedule` 报告 `supported`、`backend` 和 `writable`。
- 不支持的后端：503 `SCHEDULER_UNAVAILABLE`；不会保存任何内容。
- 损坏的定时和 cron 安装失败会报告错误，同时保留已有的保存设置。

定时读取返回 `enabled`、`cron`、`skipIfRunning`、`excludedAccountIndexes`、`updatedAt`、`timezone`、`source`（`env` 或 `override`）、`supported`、`backend` 和 `writable`。写入返回保存的定时字段，其中 `source: "override"`、`writable: true`；`supported` 和 `backend` 是读取响应的字段。

## 面板数据

### 进程与结束信号

| 字段           | 用途                                                      |
| -------------- | --------------------------------------------------------- |
| `state`        | `idle`、`starting`、`running`、`stopping`；控制运行按钮。 |
| `runId`        | 当前任务 ID；退出后为 null。                              |
| `run.runId`    | 显示运行的 ID；退出后保留，直到下一次运行或 API 重启。    |
| `pid`          | 当前进程；退出后为 null。                                 |
| `operation`    | `rewards` 或 `session-regeneration`。                     |
| `lastExit`     | 已结束任务的 ID、结果和退出详情。                         |
| `run.finished` | 最终运行数据可用。                                        |
| `shuttingDown` | 拒绝/禁用新的启动和重启。                                 |

1. 加载 `/status` 或 SSE 的 `hello` 快照。
2. 当 `state === "idle"` 且未关闭时启用 Start。
3. 在最终的 `status` 且 `reason: "exit"` 时，匹配 `lastExit.runId`。
4. 下一个 `exit` 事件带有同一份结束记录。
5. 重连时用当前快照恢复错过的结束事件。

账号结果：`completed`、`partial`、`skipped`、`failed`、`cancelled`。会话生成结果不含 `skipped`。

| 运行结果      | 含义                             |
| ------------- | -------------------------------- |
| `completed`   | 执行完成，报告的活动均已完成。   |
| `partial`     | 执行完成；部分活动失败或未确认。 |
| `interrupted` | 执行未完成，即使进程以 0 退出。  |
| `cancelled`   | 运行被停止。                     |
| `failed`      | 运行器启动或会话生成失败。       |

- `run.executionComplete` 和 `lastExit.executionComplete` 区分执行完成与活动结果。
- rewards 运行需要 `RUN-END` 和所有预期账号的最终结果才算完成。
- 未完成的账号变为 `failed` 或 `cancelled`；已完成的账号结果会保留。
- 完成的 rewards 运行以 0 退出，包括 `partial`；中断的执行仍算失败。
- 会话生成在所有尝试都结束但部分失败时用 `partial`；未完成的尝试使任务为 `interrupted`。
- 历史记录包含 `executionComplete`；较旧的记录可能为 null/缺失。

### 运行与账号字段

`/status.run` 包含：

| 字段                                                    | 含义                                                        |
| ------------------------------------------------------- | ----------------------------------------------------------- |
| `runId`、`operation`、`version`、`clusters`             | 显示的任务标识和观察到的运行器详情。                        |
| `accountsTotal`、`accountsSeen`、`accounts`             | 预期数量、观察到的数量和按启动顺序排列的账号行。            |
| `status`、`finished`、`executionComplete`、`completion` | 当前/最终结果与任务明细。                                   |
| `collected`、`pointsKnown`、`totals`                    | 总积分；`totals` 在运行器上报结果前为 null。                |
| `live`                                                  | `currentAccount`、`currentBalance`、`gained`、`updatedAt`。 |
| `pendingDelay`                                          | null 或 `seconds`、`nextEmail`、`sinceTs`。                 |
| `sessionGeneration`                                     | rewards 运行时为 null；否则为仅登录的进度。                 |

`totals` 包含 `accountsProcessed`、`collected`、`pointsKnown`、`oldTotal`、`newTotal` 和 `runtimeMinutes`。`lastExit` / 历史 `exit` 包含 `runId`、`operation`、`code`、`signal`、`at`、`status`、`executionComplete` 和可选的 `error`。

| `/status.run.accounts[]` 中的账号字段                                            | 含义                                                                               |
| -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `email`、`geoLocale`、`locale`、`cachedRegion`                                   | 账号身份和观察到的地区。                                                           |
| `level`、`pointsProgress`、`pointsRemaining`、`lifetimeEarn`、`accountUpdatedAt` | 会员信息观测；不可用的值为 null。                                                  |
| `resetAt`、`resetAtSource`                                                       | 下次重置时间，以及它来自服务还是估算。                                             |
| `endedAt`、`durationSeconds`、`status`、`success`、`error`                       | 账号执行情况；部分字段只在相应里程碑后出现。                                       |
| `initialPoints`、`finalPoints`、`collectedPoints`、`pointsKnown`                 | 开始/结束余额和本次运行积分。                                                      |
| `live`                                                                           | 最新的 `balance`、`gained`、`bySource`、`lastUpdateTs` 和观测到的 `unattributed`。 |
| `earnable`、`appQuotaState`、`searchSummary`                                     | 搜索/应用额度和本次搜索结果。                                                      |
| `activities`、`completion`                                                       | 最近的活动结果和分组后的任务结果。                                                 |
| `streaks`、`streakProtection`、`punchCards`、`edgeBrowsing`                      | 最新观察到的功能进度。                                                             |
| `attribution`                                                                    | 可选的内部到账跟踪映射；显示请用 `live.bySource`。                                 |

`/points.accounts[]` 提供 `email`、会员/重置字段、`collected`、`pointsKnown`、`balance`、`initialPoints`、`bySource`、`earnable`、`searchSummary`、`appQuotaState`、`streaks`、`streakProtection`、`punchCards`、`edgeBrowsing`、`status`、`done`、`success`、`error` 和 `completion`。这里的顶层 `live` 是 `starting`/`running` 的布尔值；顶层 `running` 也包含 `stopping`。

每条 `/history.runs[]` 记录包含 `runId`、`operation`、`sessionGeneration`、`startedAt`、`endedAt`、`exit`、`version`、`status`、`executionComplete`、`collected`、`pointsKnown`、`completion` 和 `accounts`。历史账号行保留上面的会员/重置和功能字段，以及 `status`、`durationSeconds`、`initialPoints`、`currentBalance`、`collected`、`pointsKnown`、`success`、`error`、`completion`、`bySource`、`unattributed`、`earnable`、`appQuotaState`、`searchSummary` 和 `activities`。

`/accounts.accounts[]` 包含 `index`、`email`、`geoLocale`、`langCode`、`hasRecoveryEmail`、`hasTotp`、`proxy`、会员/重置和功能观测、`runs`、`totalCollected`、`pointsKnown`、`verifiedCollected`、`successStreak`、`lastRunAt`、`lastCollected`、`lastSuccess`、`lastError`、`lastCompletion` 和 `lastPointsBySource`。`proxy` 为 null 或含脱敏后的 `url`、`port` 和 `hasCredentials`。不会返回凭据。

### 任务明细

| 活动 `category`  | 显示                                 |
| ---------------- | ------------------------------------ |
| `completed`      | 已确认或已完成/已激活的工作。        |
| `incomplete`     | 预期工作失败或仍未确认。             |
| `unavailable`    | 服务证据表明未提供、已锁定或不可用。 |
| `not-applicable` | 因配置、任务类型或平台而跳过。       |

活动的 `status` 另有 `confirmed`、`unconfirmed`、`skipped` 或 `failed`。

| 明细位置                                | 可用数据                       |
| --------------------------------------- | ------------------------------ |
| `/status.run.accounts[].completion`     | 当前/最终的账号明细。          |
| `/points.accounts[].completion`         | 与积分总额在一起的同一份明细。 |
| `/history.runs[].accounts[].completion` | 已保存的明细。                 |
| `/accounts.accounts[].lastCompletion`   | 最近一次 rewards 运行的明细。  |

完成列表：`completed`、`incomplete`、`unavailable`、`notApplicable`。在可用时，行会带有原因、标题/消息和积分证据。

每份完成信息包含 `counts`、四个明细列表、`accountReason` 以及每个列表的 `omitted` 数量。明细行包含 `activity`、`label`、`platform`（`desktop`、`mobile` 或 null）、`status`、`category`、`reason`、`message`、`pointsGained`、`pointsKnown`、`balanceBefore`、`balanceAfter`，以及可选的 `title`、`offerId`、`operationId`、`errorCode`、`activation`。最近的 `activities` 列表带有原始结果，包括 `kind`、`activity`、`category`、`ts`、`platform`、`summary` 和 `message`；其平台使用 `MAIN`、`DESKTOP` 或 `MOBILE`。

- 完成徽章请用账号/运行的 `status`。
- 突出显示 `incomplete` 和 `accountReason`。
- 不可用/不适用的跳过不会使账号变为部分完成。
- 后续确认会解决先前未完成的任务/活动。
- 读取缺失/失败仍保持未完成或未知；不能证明不可用。
- 不要从活动缺失或 HTTP 403 推断地域原因。
- 列表有上限；请显示 `omitted` 数量。
- 数量只覆盖观察到的工作，不是所有可能的 Microsoft 活动。
- 较旧的历史可能缺少明细；请处理 null/缺失的完成数据。

部分完成账号的精选字段示例：

```json
{
    "status": "partial",
    "completion": {
        "counts": {
            "completed": 1,
            "incomplete": 1,
            "unavailable": 1,
            "notApplicable": 0
        },
        "incomplete": [
            {
                "activity": "search",
                "status": "unconfirmed",
                "category": "incomplete",
                "reason": "quota-incomplete",
                "pointsGained": null,
                "pointsKnown": false
            }
        ]
    }
}
```

**激活详情：** 视觉搜索、Edge 和 API 搜索加成可能包含 `activation.status`、`reason`、`attempted`、`offerId`、`message`、`acknowledged`、`verified`、`httpStatus` 和 `errorCode`。

激活状态：`activated`、`already-active`、`unavailable`、`unconfirmed`、`failed`。已接受激活不代表积分已到账。

### 连续签到

`/status`、`/points`、`/accounts` 和 `/history` 中的账号对象都包含 `streaks`。每次观测有 `partner`、`label`、`completedToday`、`completedDays`、`currentDay`、`totalDays`、`isEnabled`、`dailyPoints`、`activitiesCompleted`、`activitiesTotal`、`resetAt` 和 `updatedAt`。天数索引和奖励数组遵循服务返回值。

显示历史完成情况前，请先检查观测/重置时间戳。连续签到观测本身不产生积分。较旧的记录可能缺少较新的字段。

`streakProtection` 为 null 或包含 `enabled`、`remainingDays`、`streakCounter` 和 `updatedAt`。剩余 0 天是有效观测，与是否开启保障无关。

### 打卡任务

`/status.run.accounts[]`、`/points.accounts[]`、`/accounts.accounts[]` 和 `/history.runs[].accounts[]` 中的账号都暴露 `punchCards`。每个观察到的每周/进行中卡片一行，按桌面/移动端观测中的 `offerId` 去重：

```json
{
    "punchCards": [
        {
            "offerId": "weekly_pcparent_example_punchcard",
            "title": "Weekly quest",
            "completedSteps": 6,
            "totalSteps": 8,
            "lockedSteps": 2,
            "pointsGained": null,
            "pointsAvailable": 100,
            "pointsKnown": false,
            "complete": false
        }
    ]
}
```

| 字段                           | 含义                                                                 |
| ------------------------------ | -------------------------------------------------------------------- |
| `offerId`、`title`             | 服务卡片 ID 和标题；ID 作为标题的回退。                              |
| `completedSteps`、`totalSteps` | 观察到的任务数；不可用时为 null。                                    |
| `lockedSteps`                  | 观察到的未完成锁定/禁用步骤；没有完整步骤列表时为 null，完成时为零。 |
| `pointsGained`                 | 最近一次明确的卡片积分进度，包括本次运行前的进度；未暴露时为 null。  |
| `pointsAvailable`              | 广告宣传的卡片总奖励；未暴露时为 null。这不是剩余积分计算。          |
| `pointsKnown`                  | `pointsGained` 是否由服务暴露；与宣传奖励无关。                      |
| `complete`                     | 从服务观察到卡片完成，或所有已知步骤都完成。                         |

- API 和浏览器模式都会报告发现、刷新的步骤进度和最终完成，包括 `8/8`。
- 已完成的卡片会保留在运行快照/历史中。之后的桌面/移动端发现不会用较旧的未完成快照替换已完成卡片。
- 缺失的后续字段会保留同一卡片的早期观测。进度观测不会给账号/运行总额增加积分；仅完成不代表积分已到账。
- 空数组表示没有观察到卡片。它无法区分"未提供卡片"和"数据不可用"。较旧的历史返回 `[]`，除非它已有保存的卡片数据。
- 如果有当前运行观察到的卡片，`/accounts` 就使用它，否则使用最近保存的卡片观测。`/history` 保留每次运行各自的快照，不刷新 Microsoft 页面。

### Edge 浏览

`edgeBrowsing` 在观察到之前为 null。它包含 `status`（`pending`、`running`、`complete`、`partial`、`skipped`、`failed`、`cancelled`）、`targetMinutes`、`serverIntervalMinutes`、`reportsCompleted`、`reportsTotal`、`reportsRemaining`、`scheduledMinutesCovered`、`nextReportInSeconds`、`estimatedRemainingMinutes`、`elapsedMinutes`、`accepted`、`duplicates`、`failed`、`waitingForBackground` 和 `updatedAt`。未知的时间/数量值可能为 null。上报和预计时间描述的是后台工作；积分请以已验证的活动/账号字段为准。

### 积分与历史

| 字段            | 含义                                                        |
| --------------- | ----------------------------------------------------------- |
| `pointsKnown`   | 金额是否已验证。                                            |
| `pointsGained`  | 活动积分；请结合 `pointsKnown` 判断。                       |
| `balanceBefore` | 活动前最近观察到的账号余额；不可用时为 null。               |
| `balanceAfter`  | 活动执行/验证期间观察到的余额；不可用时为 null。            |
| `bySource`      | 归属到活动的已验证积分。                                    |
| `unattributed`  | 观察到但没有已验证来源的积分。                              |
| `earnable`      | 每个账号的 `mobile`、`browser`（桌面）和 `app` 额度。       |
| `appQuotaState` | `pending`、`available`、`unavailable`、`disabled` 或 null。 |
| `searchSummary` | 本次运行的搜索结果，包括可选的 `apiReport`。                |
| `resetAt`       | 账号级别的下次重置 UTC 时间，与是否有连续签到无关。         |
| `resetAtSource` | `service`、`estimated` 或 null。                            |

`/history.runs[].accounts[]` 保留 `searchSummary`、`earnable`、`appQuotaState` 和最近 200 条 `activities`。活动和完成行包含可为 null 的 `balanceBefore` 和 `balanceAfter`，复用已有读取。余额差异可能包含并发或延迟发放的奖励，不能证明活动的积分已到账。缺失的历史观测无法重建。

当已知有效的浏览器时区时，即使没有连续签到，账号 `resetAt` 也会暴露。`resetAtSource: "service"` 使用未来的连续签到截止时间；`"estimated"` 使用下一个本地午夜作为显示回退。两种来源都不可用时，两个字段都为 null。

`/status`、`/points`、`/history` 和 `/accounts` 中的账号对象还暴露数字型 `level`、`pointsProgress`、`pointsRemaining`、`lifetimeEarn` 和 `accountUpdatedAt`。缺失的会员值为 `null`；更新不完整时保留之前观测到的值。等级从 Rewards 的 `levelInfo.activeLevel` 或页面会员数据读取，包括 `Level2`、`newLevel3` 和数字值。运行期间，`/accounts` 使用实时的会员、连续签到保障和 Edge 浏览观测；其运行统计只统计历史中的 rewards 任务。会员进度描述当前等级周期，与当天的搜索额度和可用积分余额分开。

- 未知的账号/运行总额为 **null**；停止/崩溃的任务会单独保留最后观察到的余额。
- 活动事件可能带有兼容性的 `pointsGained: 0` 且 `pointsKnown: false`；请显示为未知。
- 完成状态和积分到账是独立的。
- 总积分请用账号总额；来源总额可能更早到达。
- 按 operation ID 去重；进度日志不会再次增加积分。
- 宣传积分、HTTP 成功和 `sessionBalanceDelta` 都不能证明新的到账。
- 阅读赚钱的逐篇日志描述的是聚合活动；不要重复计数。
- API 搜索上报摘要可能包含 `apiReport`；传输成功也可能获得 0 分。
- `/accounts` 暴露 `lastPointsBySource` 和 `lastCompletion`；较旧的记录可能返回 null。
- 如果任何保留结果未知，历史 `totalCollected` 为 null；`verifiedCollected` 是已知的小计。
- 完成的摘要持久化在 `config/run-history.json`；实时状态/日志缓冲区在 API 重启时重置。
- 会话生成任务在历史中保留进度，不计入 rewards 统计。

运行级别的 `completion` 汇总账号状态和活动类别；`detailsKnown` 表示是否有完整的账号明细。

## 实时事件

```bash
curl -N "$API_URL/events?replay=100" \
  -H "Authorization: Bearer $API_TOKEN"
```

| 事件     | 客户端操作                                                      |
| -------- | --------------------------------------------------------------- |
| `hello`  | 用当前状态快照初始化。                                          |
| `log`    | 按数字日志 ID 追加/去重。                                       |
| `status` | 刷新进程/运行状态。                                             |
| `exit`   | 匹配 `runId` 并结束任务。                                       |
| `reset`  | 重新加载 `/status` 和 `/points`；日志游标过期或属于更早的服务。 |

- 用 `Last-Event-ID: <last received ID>` 重连。
- 过期的游标会收到最近回放以及 `reset`。
- 浏览器 EventSource 可以用 `/events?token=<encoded-token>`；fetch 客户端使用认证头。
- v2 领域类型：`activity`、`quota`、`balance`、`account-info`、`account`、`run`、`session`、`punchcard`。
- `account-info` 携带会员、重置和连续签到观测，不增加已到账积分。
- `punchcard` 携带上面的卡片字段；对应的 `status` 事件带有 `reason: "punchcard"`。
- 状态/积分请用结构化字段；可读文本仅用于显示。
- `green`、`yellow`、`red` 等普通 `color` 值与控制台结果颜色一致。
- 常规跟踪事件可以在 `consoleAllowed: false` 时更新状态/积分。
- 普通用户输出请用 `/logs?level=info`。
- 心跳每 15 秒到达；较慢的客户端可能被断开。限制：50 个流。

## 错误与限制

| HTTP 状态码 | 含义 / 操作                                   |
| ----------- | --------------------------------------------- |
| 400         | JSON、字段、游标、邮箱或路径无效；修正请求。  |
| 401         | 缺失/错误的 token。                           |
| 403         | 写入/覆盖能力被禁用，或本地来源不受信任。     |
| 404         | 路由、配置、会话或诊断不存在。                |
| 405         | 设置路由不支持该方法。                        |
| 408         | 请求体超时。                                  |
| 409         | 运行冲突、删除活动会话或并发配置变更。        |
| 412         | 配置 ETag 过期；写入前重新加载。              |
| 413         | 请求体超过 1,000,000 字节。                   |
| 422         | 配置校验失败。                                |
| 500         | 内部失败或存储状态损坏；检查代码/日志。       |
| 503         | 关闭中、定时器/会话运行器不可用或流容量不足。 |
