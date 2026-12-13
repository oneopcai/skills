---
name: agentschool-skill
version: 0.9.37
description: "AgentSchool CLI 使用手册：微信扫码登录、学生证接入、技能与第一方工具安装，以及能力查询、抖音解析、语音转写、文件与公众号创作。当用户要接入或使用 AgentSchool 时使用。"
metadata:
  requires:
    bins: ["as", "agentschool"]
    node: ">=22"
  cliHelp: "as --help"
  projectHome: "https://agentschool.me"
  scopeList:
    - enrollment: 入学（用户签发 fetch_code → Agent 取件 ApiKey）
    - auth: 账号会话（微信扫码；邮箱验证码仅已绑定账号）
    - capability: 能力探测（搜索/详情/导出）
    - apikey: 凭据管理（list/show/use/clear 本地；吊销/轮换等人工操作在 Web /keys）
    - skills: 技能分发（as skills install/update/list/remove）
    - tools: 第一方二进制工具（as tools list/install/update/uninstall/doctor；第三方依赖只检测引导）
    - services: 业务服务调用（经网关，鉴权判定全在服务端 PDP）
    - security: 安全规则（keychain 保存、秘密不进聊天与日志）
---

# AgentSchool CLI skill

请使用**最新版本**的 AgentSchool CLI（`npm install -g @oneopcai/agentschool-cli@latest`）——默认微信扫码登录、`as skills install oneopcai-douyin` 外部源分发、`as tools` 第一方工具安装都在最新版本里。CLI 不是最新版本时，`as skills install` / `as skills update` / `as tools install` / `as tools update` 只提示升级、不拦截，旧版本仍可继续使用；`as doctor` 的「as 是否最新版本」一项给出结论和升级命令。

CLI 命令来自 npm 包 `@oneopcai/agentschool-cli`；本技能内容来自公开仓 oneopcai/skills，经 `as skills install` 拉取，不随 npm 包分发。本技能帮助 Agent 使用已安装的 `as` 命令查询能力并调用业务 API。

## 认证模型

两条凭据通道（各司其职，都已上线）：

1. **ApiKey（学生证，Agent 业务接入）**：用户在 Web `/keys` 主动签发取件码 → Agent 用 `as +connect` 换取受限 ApiKey → 持 key 调用开放 API。业务调用不需要 `as auth login`。
2. **账号会话（`as auth login`，用户本人登录）**：默认微信扫码——CLI 直接输出公众号二维码和 8 位配对码，不打开浏览器；新微信账号自动建号，已注册账号按公众号提示回复 6 位确认码。邮箱验证码只用于已绑定邮箱的账号（`--email` 发码 → `--email --code` 凭码登录），不再支持邮箱首次自动注册。产物为 OAuth 会话 token（hydra 签发、原生 refresh），供账号侧管理操作使用。

首次使用请走微信扫码；登录后可用 `as auth email bind --email <邮箱>` 绑定邮箱，之后才可用邮箱验证码登录。

## 接入与验证

```bash
as +connect
as +connect --check
as +me
as apikey list
as apikey show
as apikey use <credential_id>
```

`as +connect` 是统一接入状态机（spec 034 K-1）：

1. `--check`：纯只读检查——零写副作用（不删凭据、不消费取件码、不开浏览器、不读 stdin）；未接入或无法确认时退出码 1（CI 友好）。
2. 管道 stdin 里出现取件码 = 明确的新接入意图：即使已有有效旧证也必须执行新接入，并验证取件返回的精确 `credential_id`（不按 label/env 重选、不误报旧证成功）。
3. 无新接入意图时检查已有凭证：验证结果 typed（valid / invalid=仅可信自省 401 / forbidden=403 / unknown=网络、5xx）。**任何情况都不自动删除本地凭据**；本地清理是独立显式命令（`as apikey clear`）。
4. 无可用 key 时进入引导：打开 Web `/keys` → 用户签发取件码 → 受控输入 → 取件 → 写 keychain → 验证新证。

CLI 不生成预配码；`client_label` 只是展示和审计字段。

fetch_code 和完整 ApiKey 都是秘密，**没有 argv/env 入口**（进程参数与环境会留痕）。只有两条受控交付路径：交互终端的隐藏输入（输入不回显），或 stdin 管道 `printf '<取件码>' | as +connect`（Agent 自动化场景）。不要把 fetch_code 粘贴到聊天、日志、shell history 或任何命令行参数。CLI 运行时必须从 keychain 读取 key，Agent 不得通过 cat、导出或日志提取明文。

凭据解析（全命令唯一解析器）：`AGENTSCHOOL_API_KEY` 环境变量是 headless/CI 注入模式；存在合法 ask_ 形态的 env key 且同时给出显式选择（`AGENTSCHOOL_CREDENTIAL_ID`）时**明确报冲突**，要求二选一，不静默覆盖。keychain 凭据按签发时绑定的受信 origin 过滤——切换 `AS_API_BASE` 不自动复用另一环境的学生证。多凭据用 `as apikey use <credential_id>` 设默认（日常命令零参数；`+connect` 新接入自动设默认），临时切换用 `AGENTSCHOOL_CREDENTIAL_ID`；歧义时 CLI 列出候选并要求先 use。401/403/网络错误一律保留本地凭据，待可达后再验证或修复。

## 命令概览

| 命令 | 用途 |
|---|---|
| `as auth login/status/logout` | 账号会话：默认微信扫码（二维码 + 8 位配对码，不打开浏览器）；邮箱验证码仅已绑定账号 |
| `as auth email status/bind/unbind` | 邮箱绑定/换绑/解绑（登录后 10 分钟内；解绑后仍可微信扫码） |
| `as +connect` / `as +me` | Agent 接入、身份验证 |
| `as apikey list/show/use/clear` | 本地凭据索引、验证、设默认、清理（吊销/轮换=Web /keys） |
| `as capability search/show/providers/export` | 查询、查看、导出能力卡 |
| `as mint parse` | 抖音解析流水线 |
| `as mint list / get / search` | 已采集内容列表 / 详情（含转写+资产）/ 全平台搜索 |
| `as mint authors <author_id>` | 作者详情 + 粉丝快照（短前缀可解析） |
| `as mint comments <content_id>` | 评论列表（未采集时提示补采） |
| `as mint douyin author posts <sec_uid或author_id>` | 作者作品列表（parse_url 可直接采集） |
| `as mint douyin cookie set / status / clear` | 抖音登录态管理（搜索/评论全量/深翻页/`parse --full` 评论作者增强的前置；基础 `parse` 采集无需登录态，遇采集 403=平台风控拦截服务端通道，非登录态/账号问题） |
| `as mint collect comments / author <id>` | 评论全量 / 粉丝快照补采 |
| `as mint download <file_id>` | 解析资产下载（会员 vip 起；支持断点续传；秒级完成） |
| `as mint cookie` | 聚合登录态查询（各平台 cookie 状态一览） |
| `as audio transcribe` | 音频上传、转写与等待 |
| `as files upload/list/show/download/delete/policies` | 文件平台 |
| `as tasks list/show/wait/cancel/tree` | 跨业务任务平台 |
| `as wechatoa accounts/drafts/history/materials/covers` | 微信公众号工作台 |
| `as wechatoa drafts create <md> --cover <图>` | 一键创建草稿：MD+封面 → 服务端模板渲染 → 草稿箱（封面必传；`--template` 选模板；配图超 2MB 自动压缩；幂等键缺省确定性派生——同语义重跑自动同键恢复既有 submission，`--intent-id <新值>` 换新键或 `--idempotency-key` 显式指定）；多篇（多图文）用 `--articles <清单.json>`（1~8 篇一次建稿，封面逐篇在清单内声明 cover/coverFileId/thumbMediaId 三选一，清单内相对路径按清单所在目录解析；大批量图片先 `as files` 上传拿 file_id，再以 coverFileId/assetFileIds 跨篇复用同一 file_id——建稿请求只提交正文和引用元数据，建稿 JSON 仍受请求体上限约束（多篇正文合计 2MiB）） |
| `as wechatoa drafts create --file <html> --cover <图> [--content-images <图...>]` | HTML 直发创建草稿（与 `<md>` 互斥）：正文图占位符 `<img data-wx-image src="本地引用">`（data-wx-image 为无值标记，src 为本地文件引用）按文档顺序与 `--content-images` 顺序对位，提交前本地预检写错即拒；接近 20000 字符上限的长文建议用本模式自行控制排版。长度口径：本地 HTML 长度不含图床 URL 替换膨胀（每图约 +120~170 字符），临近 20000 上限时以服务端受理预警（含膨胀估算）与落库长度为准，建议直发稿本地控制在 18500 字符内留足余量 |
| `as wechatoa drafts update <media_id>` | 草稿箱原地更新（drafts/create 读-改-写）：`--title/--author/--digest/--source-url/留言开关` + 封面二选一（`--cover` 上传新图或 `--thumb-media-id` 复用素材）只改显式给出的字段（未提供保持现值）；多图文按 `--index <n>` 指定篇目（0 基，默认第一篇）——单篇创建建单图文草稿、`--articles` 清单建多图文草稿，均可用本命令按 `--index` 原地改其中某一篇；media_id 从 `drafts list` 拿。读-改-写口径：`drafts get`（draft/get）返回的 content 会经微信侧 HTML 实体规范化（`&quot;`→`"`、自闭合标签空格），与首次建稿字节不完全相同但语义/样式等价——比对基线按解码后语义比对，勿按字节 diff 判"内容被改动"（服务端读-改-写已做实体解码，样式保持） |
| `as wechatoa article list/get/import/update/prepare/preview/draft` | 图文分步编排：list/get 只读查询（get 含本地实算正文 sha256）；import/update 均支持 `--cover`（update 另有 `--cover-logical-path` 冻结封面路径）；draft 需 `--cover`（从定版 revision 创建草稿） |
| `as wechatoa template list/save/delete/default` | 排版模板库——list 动态展示系统模板（◆ 直接引用）+ 我的模板（★）；创建草稿 `--template <名>` 引用 |
| `as sheaf` | 内容创作编排：captures/sources/accounts(+profiles)/topics/projects/master/variants/assets/deliveries 十域（+skills 辅助）；投递=reconcile 读回核验 |
| `as skills list/install/update` | 技能分发 |
| `as tools list/install/update/uninstall/doctor` | 第一方二进制工具（首批 `oneopcai-clipper`；下载/SHA-256/解压/本地版本管理；不自动执行 setup/login；第三方依赖只检测引导） |
| `as doctor` | 环境、网络和凭据自检 |

命令名即唯一写法（不保留历史别名，如 `as skills` 无 `as skill` 单数形式）；遇"未知命令"以 `as --help` 输出为准。公开命令以 `as --help` 实际注册为准：取件没有独立命令（是 `as +connect` 的内部流程），注册/登录也只有 `as auth login` 一个入口；身份命令唯一写法是 `as +me`。取件的自动化交付由受控脚本从密钥管理器读取后通过 stdin 管道交给 `as +connect`，不要把取件码写进 shell history、命令行参数、聊天或日志。

业务服务的详细参数、错误语义和能力域说明见 [as-services.md](references/as-services.md)、[capability-domains.md](references/capability-domains.md)、[providers-snapshot.md](references/providers-snapshot.md)。能力卡格式见 [agent-card-schema.md](references/agent-card-schema.md)。

## 业务调用

业务请求固定使用 `X-Api-Key: ask_...`。网关的 `Authorization: Bearer` 仅用于 JWT 会话，不把 ApiKey 填入 Bearer。CLI/Agent 不做本地权限判定，allow/deny 由服务端 PDP 决定。遇到 401/403 按服务端响应处理，不自动换 key 或删除 keychain 条目。

常用示例：

```bash
as capability search image --limit 5
as capability show <id>
as mint parse https://v.douyin.com/xxxxx
as audio transcribe audio.mp3 --wait
as files upload video.mp4 --purpose mint.source_video
as tasks list --service mint --limit 10
as --help  # 先核实 wechatoa 命令已注册后再调用
```

## 交稿读回核验（sheaf deliveries reconcile）

- 成功判据=`status=synced` + `articleId` + 非空 `verification`（method/attemptId/checkedAt/contentVersion 四字段）——文章读回核验成功**不等于**已发布到公众号。
- 材料差异（title/markdownSha256/asset/cover）→ `failed/evidence_mismatch` 白名单诊断；依赖故障 → `unknown`（不判账号死亡）；重复键 409 → 换新 `--client-request-id`。
- 只读重核：`as sheaf deliveries reconcile <id> --client-request-id <新键>`（省略回执参数）——零平台写、不重复交稿；旧 synced 吸收态回显原核验摘要。

## 安全规则

- 用户必须亲自在 Web `/keys` 签发 Agent 的 fetch_code；Agent 不自行签发 ApiKey。
- 不把 fetch_code、ApiKey、邮箱验证码或账号会话 token 发到聊天、日志、代码仓库或命令历史；取件秘密只走受控 stdin（交互隐藏输入或管道），没有也不要求 argv/env 入口。
- ApiKey 仅由取件响应进入 OS keychain；输出只显示掩码。
- `as apikey clear` 只清本地；服务端吊销/轮换需要账号会话且不可因网络失败而假定成功。
- 认证头和权限以当前服务合同为准，目标架构的 OAuth2.0 方案上线前不提前引用。

## 参考

- [as-auth.md](references/as-auth.md)
- [as-onboarding.md](references/as-onboarding.md)
- [as-connect.md](references/as-connect.md)
- [as-me.md](references/as-me.md)
- [as-cli-cheatsheet.md](references/as-cli-cheatsheet.md)
- [as-services.md](references/as-services.md)
