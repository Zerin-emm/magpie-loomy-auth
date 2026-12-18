# Loomy 独立修改版（Magpie / OpenCode 插件）

> **独立插件声明**
>
> 本插件是 **独立维护的修改版**，不是 [magpie-community/plugins](https://github.com/magpie-community/plugins) 的上游原版发布，也不代表上游项目的立场或获得其背书。
>
> 它仍然是 **Magpie / OpenCode 的 provider 插件**（`@magpie-community/opencode-loomy-auth`），按 Magpie 插件接口加载；包名和依赖键沿用上游名称，只是为了兼容 Magpie 的本地插件依赖和已有安装，不表示它是上游原版。
>
> - **修改自：** 上游 `magpie-community/plugins` 的 [`packages/loomy`](https://github.com/magpie-community/plugins/tree/main/packages/loomy)（`@magpie-community/opencode-loomy-auth` **0.1.20**，上游 `main` `e551ae1`，2026-12-18）
> - **本修改版：** **0.1.22**（独立维护，2026-12-19）
> - **协议来源：** 请求形态最初移植自 [aimod-cc/agent2api](https://github.com/aimod-cc/agent2api)（MIT）的 `providers/loomy`
> - **许可：** MIT（原项目版权归 magpie-community contributors；本修改版同样以 MIT 发布）

[OpenCode](https://opencode.ai) / [Magpie](https://usemagpie.ai) provider 插件：**Loomy（讯飞，`loomyad.xunfei.cn`）**——登录、模型清单、聊天转发、双积分钱包与每日签到（网页会话）。

## 详细文档（Wiki）

系统性的细节放在本仓库 Wiki，本 README 保留项目概览和常用操作：

- [Wiki 首页](https://github.com/Zerin-emm/magpie-loomy-auth/wiki)
- [安装与升级](https://github.com/Zerin-emm/magpie-loomy-auth/wiki/Installation)
- [429 / 限流处理](https://github.com/Zerin-emm/magpie-loomy-auth/wiki/Rate-Limit-429)
- [每日签到与网页会话](https://github.com/Zerin-emm/magpie-loomy-auth/wiki/Check-in-and-Web-Session)
- [环境变量与配置](https://github.com/Zerin-emm/magpie-loomy-auth/wiki/Environment-Variables)
- [能力与边界](https://github.com/Zerin-emm/magpie-loomy-auth/wiki/Capabilities-and-Limits)

## 修改自哪里

| 项 | 内容 |
|---|---|
| 上游项目 | `magpie-community/plugins` |
| 上游包 | `packages/loomy`（`@magpie-community/opencode-loomy-auth`） |
| 上游基线版本 | `0.1.20`（上游 `main` `e551ae1`，2026-12-18） |
| 上游地址 | https://github.com/magpie-community/plugins/tree/main/packages/loomy |
| 本修改版 | `0.1.22`（独立维护，2026-12-19） |
| 本修改版仓库 | https://github.com/Zerin-emm/magpie-loomy-auth |
| 修改的文件 | `index.mjs`、`package.json`、`README.md`、`fake.mjs`、`index.test.mjs` |
| 运行时依赖 | 0（纯 ESM，与上游一致） |

## 修改了什么（相对上游 0.1.20）

只改了 429/限流处理、设备 ID 补全、签到网页会话自动导入和相应测试/文档；上游的登录、模型目录、聊天请求体适配、画图、视频与积分逻辑保持原样。

| 修改 | 说明 |
|---|---|
| 保留上游限流响应头 | `errorResponse` 支持附加 headers；chat、画图、视频的非 2xx 响应会保留 `Retry-After`、`x-ratelimit-*`、`x-request-id`、`x-trace-id` 等。0.1.20 只写 `content-type`，这些头会丢 |
| chat 的 429 插件内重试 | 默认最多 3 次；优先按 `Retry-After` 等待，否则按 1s → 2s → 4s 指数退避（单次上限 30s）；受 `AbortSignal` 约束；每次重试重新生成 `traceparent`/`TurnId`；用完后仍返回最后一次 429 及其响应头 |
| 可选按账号并发限制 | `LOOMY_MAX_CONCURRENCY`（默认 `0`，不限）；设为 `2` 等可限制同一账号同时进行的 chat 请求，响应体读完/取消后释放槽位；调用方既不读也不取消时 10 分钟兜底释放 |
| 手动粘贴账号的设备 ID | 没有 `userId` 时改用 `accountId`/`name` 派生 `X-Loomy-Device-ID`，不再缺这个头（仍是按账号固定的伪设备 ID，不是官方客户端本地随机持久化的安装 ID） |
| 签到网页会话自动导入（0.1.22） | 账号没有 `webSession` 时，自动读取本机 Loomy 客户端 `loomy-auth` 分区的 `loomy_web_session` Cookie（Windows，DPAPI + AES-256-GCM 解密）；登录成功会保存，签到成功会写回账号；可在登录框手动填写覆盖 |
| 版本与文档 | 版本 `0.1.20` → `0.1.21`（429）→ `0.1.22`（签到自动导入）；README 改写为独立插件说明并引用 Wiki；测试 86 pass / 0 fail |

**没有实现 / 没有改变：**

- 官方客户端的设备证据头 `X-Loomy-Device-Token` / `X-Loomy-Risk-Authorized`、`ChatId`/`MsgId`、同一 Run 固定 `TurnId`：需要宿主提供会话/运行信息或走官方设备资料流程，当前插件 API 拿不到。
- 画图、视频只透传限流头，不在插件内重试（避免重复生成/重复扣费）。
- 429 的根因仍是上游 `iflytek-spark-loomy-2` 模型服务繁忙/限流；插件内重试只能吸收短时 429，不能消除上游容量限制。

## 安装（作为 Magpie 插件）

本修改版是独立的 Magpie provider 插件，支持以下三种安装方式。**不要用 `magpie plugin add @magpie-community/opencode-loomy-auth` 或 npm 包名 `@magpie-community/opencode-loomy-auth` 安装本修改版**——那会取上游原版 `0.1.20`，不是这里的 `0.1.22`。

### 方式一：Magpie 界面直接添加（推荐）

Magpie 的插件页支持自行添加，不要求先发布到 npm：

1. 打开 Magpie → 顶部 **插件** → **发现**。
2. 页面底部找到 **“已有想装的?”** 输入框（占位文字：`npm 包名、GitHub 仓库 (github:owner/repo) 或本机文件夹`）。
3. 输入本修改版的 GitHub 仓库：

   ```
   github:Zerin-emm/magpie-loomy-auth
   ```

   或点击输入框右侧的文件夹按钮，选择本机插件文件夹（包含 `package.json` 的目录，例如 `D:\wenjian\Project\Default\loomy\_loomy_upstream\packages\loomy`）。
4. 点击右侧 **安装**。安装完成后在 Loomy 插件里登录（短信验证码或粘贴 session）。

> `github:Zerin-emm/magpie-loomy-auth` 安装的是仓库默认分支 `main` 的当前内容；本仓库根目录就是插件目录（`package.json` 在根目录）。也可以从 [Release v0.1.22](https://github.com/Zerin-emm/magpie-loomy-auth/releases/tag/v0.1.22) 下载 tgz，用方式三安装。

### 方式二：本机文件夹

在 Magpie → 插件 → 发现 → 底部“已有想装的?”输入框右侧点击文件夹图标，选择本机插件目录（含 `package.json`）后点 **安装**；或在插件目录手动配置依赖后运行 `bun install`。

### 方式三：本地 tgz（离线/手工）

1. 从 [Release v0.1.22](https://github.com/Zerin-emm/magpie-loomy-auth/releases/tag/v0.1.22) 下载 `magpie-community-opencode-loomy-auth-0.1.22.tgz`，放到 Magpie 插件目录下的 `dist/`（本机为 `C:\Users\admin\.config\magpie\plugins\dist\`）。
2. 在插件目录的 `package.json` 中把依赖指向它：

   ```json
   "@magpie-community/opencode-loomy-auth": "./dist/magpie-community-opencode-loomy-auth-0.1.22.tgz"
   ```

3. 在插件目录安装并重启 Magpie：

   ```
   bun install --force --prefer-offline
   ```

### 登录

```
magpie plugin login loomy     # 选「短信验证码登录」或「手动粘贴 session」；签到用网页会话可留空（自动读本机 Loomy 客户端）或手动填 loomy_web_session
```

> 说明：包名仍为 `@magpie-community/opencode-loomy-auth`，是为了让 Magpie 把它识别为同一个 Loomy provider 插件、兼容现有依赖与账号配置；本修改版不是上游原版发布。安装本修改版前，建议先移除/替换上游同名的 Loomy 插件，避免两个版本并存。

## 能力

- **登录**：`短信验证码登录`（发码 → 输入 6 位码完成，session **14 天**）或 `手动粘贴 session`。
- **无续期接口**：session 过期（业务码 `020002`/`100002`）需重新登录（短信或粘贴）。网关对失效的 session 回 HTTP 200 加业务码（对话、画图也一样），插件把它报成 401 并告诉 magpie 登录已失效；其它业务码报成 502，带上厂商的原话。HTTP 401/403 只有带着这两个业务码才算登录失效；不带的（代理、防火墙拦下的请求）报成 502 并保留登录，magpie 换下一个账号，不会要求重新登录。登录失效的提示会写上这次登录的日期。
- **聊天**：`POST {modelBase}/chat/completions`，OpenAI 形态基本透传，两处适配（参照实现 `reasoning_patch` / `images.rs`）：思考档折进 low/medium/high（超档删除）、旧版 DeepSeek（deepseek-v4-flash-0731）的 data-URI 图片转 `<image_base64>` 标记（只有 deepseek-v4-flash / -0731；DeepSeek-V4.1-Flash 和 deepseek-v4-flash-1017 收 OpenAI `image_url`，不转，#811、#1139）；SSE；请求头必须带 `charset=utf-8`（上游对无 charset 的 body 按 GBK 解码）。聊天和画图都带上 Loomy 2.0 客户端自报的身份头：`X-Loomy-Client: loomy-desktop/2.0.0`（聊天另带 `X-Loomy-Kernel: pi/1.4.0`）、`traceparent`、`TurnId` 和每个账号固定的 `X-Loomy-Device-ID`（#1970）。请求超过 Loomy 的大小上限时网关回 400「请求有误，请重试；若多次出现请更新应用版本」，这话既不匹配 magpie 的 `tooLongRe`（对话太长）也不匹配 `bodyCapWords`（请求体字节超限），整轮就停在那里，组里的其他成员也不会被问；插件把这样的 400 按它本来的意思报成 413（`request_too_large`，带上请求的字节数和厂商原话），magpie 于是学着这个上限、把后续请求裁到上限内（丢掉历史里最老的图片），并去问能接住这个请求的其他成员（#2083）。上限计的是**送给模型的全部内容**（2026-12-11/12 实测）：消息内容（含 system）和工具的 schema 都算（3,000,000 字内容单独能过，同一份内容再带约 1.9 MB 工具定义就被拒），`tool_calls` 的 arguments 也算；一条消息 3,145,476 字节内容能过、3,145,477 被拒。不是字符数（同样 1M 中文字符是 3 倍字节，会被拒），也不是包在外面的那层 JSON（同样的 body 用美化过的 JSON 发、内容更短，就能过）。插件量的是自己发出去的整个 body，比网关数的多几百字节，所以上限取 3 MiB 减一点余量。
- **画图**：`POST {modelBase}/images/generations`（doubao-seedream-5-lite / qwen-image-3.0-pro / Hy-Image-3.5-preview），body 按 magpie 写的原样透传，`Accept: application/json`（不是 SSE），回答是普通 JSON（`data[].url`、`points_consumed`）。401/403 同对话：带登录失效业务码才算失效。`/images/edits`（改图）暂不转发：magpie 发给插件的改图是 multipart，Loomy 网关收不收这种改图没有实测过（#609）。
- **视频**：Seedance 2.0 / 2.0 Fast / 2.5 等视频模型，按 Loomy 2.0 客户端自己的视频接口走同一网关：`POST {modelBase}/videos` 创建任务（`{model, prompt, size, seconds, generate_audio, frame_images}`，带 `Idempotency-Key`），`GET {modelBase}/videos/{id}` 查进度，`GET {modelBase}/videos/{id}/content` 取 mp4（跳转到下载地址时不带登录态，只跟随公网 https 地址）。magpie 发来的 OpenAI 形态请求在插件里改写：尺寸只有 720p（1280x720，默认）和 1080p（1920x1080），Fast/Mini/Flash 模型只有 720p；时长 4–15 秒；默认带音频；只收一张首帧图（不收尾帧和参考图）；请求体上限 3 MiB。超出这些的请求在插件里直接拒绝，不发给 Loomy。任务状态 `acceptance_unknown` 当作进行中，`cancelled`/`expired` 当作失败并说明原因。
- **模型**：登录前给静态表（2026-10-16 实抓 `/api/v1/models` 的 chat 模型：DeepSeek-V4.1-Flash / deepseek-v4-flash-0731 / MiniMax-M3 / Kimi-k2.6 / qwen-3.8-max / GLM-5.3-Flash / qwen3.8-flash / spark-x / mimo-v2.5 / auto），登录后以 `GET /api/v1/models` 的实时目录为准（能力位读 `capabilities`，模型能输入/输出什么读 `capabilities.input_modalities`/`output_modalities`，和 Loomy 2.0 客户端一样；2026-11 起目录行是扁平的 `{id, type, input_modalities, context_length, max_output_tokens}`，`type: "video"`/`"image"` 即视频/图片模型，扁平的 `input_modalities` 只补不减（它把能读图的 qwen-3.8-max 标成纯文本），`max_output_tokens` 作输出上限；视频模型因此出现在 magpie 的视频模型列表里；展示名尾部倍率 `(x3.0)` 拆为 rate 字段）。静态表里实时目录没列的 id 登录后不再给出：Loomy 对已下线的 id 不报错，而是悄悄用 spark-x2.6-low 回答（plugins#2273）。`auto` 与自己加的模型保留；目录读不到或为空时保留原表。
- **余额（usage）**：`GET /api/v2/points/records?...` → 永久积分 + 每日赠送积分两个窗口；每日窗口用厂商自己的 `dailyLimitPoints`/`dailyRemainingPoints` 报「已用/剩余/上限」，厂商未带这一对时按无上限的余额展示（不编造上限）。响应缺余额字段时报 error（"未知"不冒充 0）。路由读的是两者合计的「积分合计」窗口（已用 = 每日已用，上限 = 已用 + 每日剩余 + 永久积分），两个钱包作为 aside 并列展示：每日积分用完、永久积分还有时账号仍可路由；每日剩余积分在北京时间零点失效，用 `runsOutAt`/`runsOut` 报出，让路由先花掉它们。
- **每日签到（checkin）**：`POST https://loomy.xunfei.cn/api/workspace/points/daily-check-in`，带网页会话 Cookie `loomy_web_session`，body `{"businessDate":"YYYY-MM-DD"}`（北京时间的日期，和机器所在时区无关）。这是网页上真正让当日赠送积分入账的签到（plugins#2489）。以前用的网关 `POST /api/v1/points/first-login` 每次都回成功却不发当日积分，插件据此显示「已签到」是假的，现在不再调用它。
  - **要网页会话**：客户端登录拿到的网关 session 不能当 `loomy_web_session` 用，也没有接口能换（#2489 实测 401/404）。0.1.22 起，插件会优先自动读取本机 Loomy 客户端 `loomy-auth` 分区里的 `loomy_web_session` Cookie（Windows）；读不到时，请在 loomy.xunfei.cn 网页登录后，从浏览器 Cookie 复制 `loomy_web_session` 的值，登录（短信或粘贴）时填进可选的「网页会话」一栏。没填且自动读取失败时，账号照常对话，签到报失败并说明缺什么，不发任何请求。
  - **判定**：回答 `success: true` 且 `data.dailyCheckIn` 是 `status: "claimed"`、`businessDate` 等于今天，才算今天已签到，记为 `done`（消息里带厂商给的积分数）。这个接口幂等，重复调用回答一模一样，分不出这一次是不是新领的，所以从不报 `claimed`，也不报 `credit`。其它回答（400 `INVALID_REQUEST`、日期不对、`success` 不是 true）都是失败并带上厂商原话；401 或跳转说明网页会话多半过期，不影响账号的登录状态。

## 429 / 限流处理（本修改版行为）

- **保留上游限流头**：chat、画图、视频的非 2xx 响应会把上游的 `Retry-After`、`x-ratelimit-*`、`x-request-id`、`x-trace-id` 等响应头带到插件返回的响应里，错误体仍带厂商原文。Magpie 可据此决定等待/休息时长；上游 0.1.20 只写 `content-type`，这些头会丢。
- **chat 的 429 在插件内重试**：默认最多重试 **3** 次，优先按上游 `Retry-After` 等待，没有该头时按 **1s → 2s → 4s** 指数退避（单次等待上限 30s）；每次重试重新生成 `traceparent`/`TurnId`，并受传入的 `AbortSignal` 约束；用完后仍返回最后一次 429 及其响应头。
- **可选按账号并发限制**：`LOOMY_MAX_CONCURRENCY`（默认 `0`，不限；设为 `2` 等可限制同一账号同时进行的 chat 请求，响应体读完/取消后释放槽位；调用方既不读也不取消时 10 分钟兜底释放）。
- **设备 ID 补全**：短信登录仍按 `userId` 派生 `X-Loomy-Device-ID`；手动粘贴 session 的账号改用 `accountId` 派生，不再缺这个头。它仍是按账号固定的伪设备 ID，不是官方客户端本地随机持久化的安装 ID。
- **注意**：429 的根因是上游 `iflytek-spark-loomy-2` 模型服务繁忙/限流；插件内重试只能吸收短时 429，不能消除上游容量限制。Magpie 自己也会重试 429，插件内重试会与其叠加；若只希望 Magpie 重试，设 `LOOMY_429_RETRIES=0`。

### 本修改版新增的环境变量

| 变量 | 默认 | 说明 |
|---|---|---|
| `LOOMY_429_RETRIES` | `3` | chat 的 429 最大重试次数；`0` 关闭插件内重试，只依赖宿主（如 Magpie） |
| `LOOMY_429_RETRY_BASE_MS` | `1000` | 没有 `Retry-After` 时的首次退避毫秒数 |
| `LOOMY_429_RETRY_MAX_MS` | `30000` | 单次等待上限（毫秒） |
| `LOOMY_MAX_CONCURRENCY` | `0` | 同一账号同时进行的 chat 请求上限；`0` 为不限 |
| `LOOMY_DISABLE_OFFICIAL_COOKIE` | `0` | 设为 `1` 禁用自动读取本机 Loomy 客户端 Cookie（只用登录时填的 `webSession`） |
| `LOOMY_USER_DATA` | `%USERPROFILE%\.loomy` | Loomy 客户端用户数据目录（读取 `Local State` 与 Cookie 库） |
| `LOOMY_COOKIE_DB` | 自动拼接 | 自定义 Loomy Cookie 数据库路径（一般不设，调试/镜像用） |

## 0.1.22 签到网页会话自动导入

截图里的“签到失败：需要网页会话 loomy_web_session，这个账号没有”是因为 Magpie 账号里只保存了网关 session，而网页签到用的是另一份 Cookie。0.1.22 起：

- Windows 上优先从本机 Loomy 官方客户端读取：`%USERPROFILE%\.loomy\Partitions\loomy-auth\Network\Cookies` 中的 `loomy_web_session`；
- 按 Chromium 规则用 `Local State` 的 DPAPI 保护密钥解密（AES-256-GCM；只在本机内存中处理，不打印 Cookie）；
- 登录时自动写入账号的 `webSession`；签到发现账号没有时也会再读一次，并写回 Magpie 账号；
- 读不到（客户端未登录、Cookie 过期、非 Windows）时，仍保留手动粘贴 `loomy_web_session` 的方式，失败文案会说明自动读取也失败；
- 设置 `LOOMY_DISABLE_OFFICIAL_COOKIE=1` 可完全关闭自动读取。

## 账号域签名说明

登录两步（`POST https://account.xfinfr.com/login/phone/{sendMsgCode,checkCode}`）带 HMAC-SHA1 签名头（9 段待签串，AK/SK 为客户端内置常量），插件按参照实现同款实现（见 `index.mjs` 的 `signHeaders`）。

## 上游地址环境变量（测试 / 镜像用，与 agent2api 同名）

| 变量 | 默认 |
|---|---|
| `LOOMY_XFYUN_BASE_URL` | `https://account.xfinfr.com`（登录域，HMAC 签名；来自客户端安装包 `app.asar` 内解密的 `.env.prod` 的 `VITE_XFYUN_BASE_URL`，是讯飞账号域 CAccount 自己的 host） |
| `LOOMY_POINTS_BASE_URL` | `https://loomyad.xunfei.cn`（积分/模型网关） |
| `LOOMY_WEB_BASE_URL` | `https://loomy.xunfei.cn`（网页，每日签到） |

## 测试

在本目录（独立插件目录）运行：

```
bun test
```

测试打到本地假上游（`fake.mjs`），不触网、不使用真实 token。本修改版实测：**86 pass，0 fail，498 expect() calls**（`magpie-bun` 1.4.5）。

## 许可

MIT。原项目（`magpie-community/plugins`）版权归 magpie-community contributors；请求逻辑最初移植自 [aimod-cc/agent2api](https://github.com/aimod-cc/agent2api)（MIT）；本修改版同样以 MIT 发布，修改部分由本修改版维护者负责。使用、修改或再分发时请保留本来源说明。
