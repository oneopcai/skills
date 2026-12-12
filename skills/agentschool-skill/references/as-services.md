# as services — 业务服务命令（tasks / mint / wechatoa）

> 全部经网关受保护路由（ApiKey 走 `X-Api-Key`；`Authorization: Bearer` 槽位属于会话 access token → PEP → PDP），
> 鉴权与租户上下文由服务端解析；CLI 不做授权判定、不缓存 allow/deny。
> 自部署/本地栈：先 `export AGENTSCHOOL_API_BASE=http://localhost`（兼容 `AS_API_BASE`）。

## as tasks — 任务平台统一入口（跨业务）

所有业务重活（解析/转写/发布）都以任务形态落地，`tasks` 是统一观察与控制面。

| 命令 | 用途 | 备注 |
|---|---|---|
| `as tasks list` | 任务列表（跨业务） | `--service` / `--status` / `--type` 过滤 |
| `as tasks show <taskId>` | 任务详情 | 含 `progress` / `stage` / `result` |
| `as tasks wait <taskId>` | 等待终态（统一轮询） | `--timeout` 控上限；所有业务共用 |
| `as tasks cancel <taskId>` | 取消任务 | 终态任务返回 409 |
| `as tasks tree <taskId>` | 子任务树 | 父子编排可视化 |

## as audio — 音频转写平台

| 命令 | 用途 | 备注 |
|---|---|---|
| `as audio transcribe <file>` | 本地音频一行转写 | CLI 编排：Files 流式上传（purpose=audio.transcription_input）→ Audio JSON 提交；`--wait` 轮询出全文，`--timeout` 控等待上限 |
| `as audio transcribe --file-id <uuid>` | 复用已上传文件 | 跳过全部上传调用，直接提交转写 |
| `as audio clone / tts / realtime` | 路线图占位 | 未交付，非零 exit |

## as files — 文件平台

| 命令 | 用途 | 备注 |
|---|---|---|
| `as files upload <file> --purpose <p>` | 流式上传 | SHA-256 流式计算；`--retention-seconds` 可选 |
| `as files list` | 文件列表 | `--purpose/--status/--limit/--offset` 过滤分页 |
| `as files show <fileId>` | 文件详情 | 元数据 + 生命周期状态 |
| `as files download <fileId>` | 下载文件（支持断点续传） | 中断后重跑同命令自动继续；`--output` 指定路径，默认拒绝覆盖，`--force` 放行 |
| `as files delete <fileId>` | 删除文件 | 服务端软删除（204） |
| `as files policies` | 查 purpose 策略 | 扩展/MIME/大小上限的权威来源 |

## as mint — 抖音解析

| 命令 | 用途 | 备注 |
|---|---|---|
| `as mint parse <url>` | 一键解析抖音视频 | 查重→提交→等待→输出标题/作者/转写；内部即任务链；基础采集无需登录态 |
| 旧 mint 转写命令（弃用别名） | 弃用 | 已迁 `as audio transcribe` |
| `as mint sources` | 采集记录查询 | 子命令 `check` |

## as wechatoa — 微信公众号服务

`wechatoa` 是微信公众号官方 API 封装服务（账号、凭据、素材上传与草稿箱）。

| 命令 | 用途 |
|---|---|
| `as wechatoa accounts list` | 公众号配置列表 |
| `as wechatoa accounts verify <accountId>` | 公众号连通性自检 |
| `as wechatoa drafts create` | 创建草稿：单篇（MD 或 HTML 直发，封面必传）或多图文 `--articles <清单.json>`（1~8 篇一次建稿，封面逐篇在清单内声明 cover/coverFileId/thumbMediaId 三选一；大图先传 `as files` 再以 coverFileId/assetFileIds 引用）；幂等键缺省确定性派生，`--intent-id <新值>` 换新键或 `--idempotency-key` 显式指定 |
| `as wechatoa drafts list / get / update / delete` | 微信侧草稿箱管理（update 原地更新标题/作者/摘要/封面——未提供的字段保持现值） |
| `as wechatoa materials list / get / delete` | 素材库（图片/音频等已上传素材） |
| `as wechatoa history list / get` | 发布历史 |
| `as wechatoa covers` | 封面库（历史草稿用过的封面图） |

## 全链工作流（抖音 → 转写 → 公众号）

```bash
as mint parse https://v.douyin.com/xxxxx/   # → taskId + 标题/作者/转写
as tasks tree <taskId>                       # 看父子编排（parse→media→asr 子任务）
as audio transcribe ./interview.mp3 --wait   # 本地音频一行转写（上传+提交+等全文）
as files list --purpose audio.transcription_input  # 查已上传的转写输入文件
as wechatoa accounts list                     # 列公众号配置（verify <accountId> 自检连通性）
as wechatoa materials list                    # 素材就位情况
as wechatoa drafts create --help               # 按当前参数集创建草稿
```

## 错误语义（网关链）

| 码 | 含义 | Agent 行动 |
|---|---|---|
| `502 pdp_unhealthy`（body 带 `pdp_status`） | PDP 可达但内部故障 | 服务端问题，稍后重试 |
| `503 pdp_unreachable` | 连不上 PDP | 服务端问题，稍后重试 |
| `401 credential_invalid` | 凭据缺失/无效 | `as apikey show` 自检 |
| `403 <reason>` | PDP 拒绝（reason 说明原因） | 按 reason 处理（如 `tenant_context_invalid`=租户归属问题） |

## 进阶用法（详细版，2026-09-20 从 onboarding 文档下沉）

### mint 解析语义

- **登录态边界**：`as mint parse` 基础解析与采集在服务端通道执行，无需抖音登录态；遇采集 403=服务端采集通道被平台风控拦截（非登录态/账号问题，录 cookie 无用，可稍后重试或反馈）。`--full`（评论全量+作者粉丝快照）依赖登录态——先 `as mint douyin cookie set`
- **多 URL 批量**：`as mint parse <url1> <url2> ...` ——滚动并发池（并发数由服务端集中管控，用户无需传参），逐个完成逐个出详情块，聚合报告落 `~/.agentschool/mint/_batch_*.json`
- **查重短路**：已采集过的 URL 直接跳过（不消耗 ASR 配额）；失败过的 URL 会明确显示上次失败原因并指路 `--retry`
- **常用参数**：`--skip-transcribe`（省配额跳转写）/ `--full`（评论全量+作者粉丝快照，需登录态）/ `--retry`（全链重跑）/ `--transcribe-only`（补转写：对跳过/失败转写的内容用已上传音频快速补齐并回写，10 秒级）/ `--no-wait`（只拿 task_id）
- 中断等待（Ctrl-C）不丢任务：`as tasks wait <task_id>` 续接
- 终态输出带 `🆔 内容ID`：`as mint get <id>` 详情 / `as mint comments <id>` 评论 / `as mint download <file_id>` 资产下载（支持断点续传：中断后重跑同命令自动继续）

### 任务平台（统一入口）

```bash
as tasks list --service mint --limit 5    # --service/--status/--type 过滤
as tasks show <task_id>                   # 详情（progress/stage/result）
as tasks wait <task_id>                   # 等待终态
as tasks cancel <task_id>                 # 取消
as tasks tree <task_id>                   # 子任务树（--max-depth 控层数）
```

task_type 命名 `<service>.<action>`（如 `mint.douyin_parse`）。

### wechatoa 创建草稿规则

- **微信草稿必须带封面**：`--cover <图>` 上传（jpg/png）
- **多图文创建（`--articles <清单.json>`）**：清单 `{ "template"?: 模板名, "articles": [{ "file": "a.md 或 a.html", 封面三选一: "cover": "封面图" / "coverFileId": "Files 引用" / "thumbMediaId": "复用素材", "title"?/"author"?/"digest"?/"sourceUrl"?, "assets"?: MD 配图根, "contentImages"?: html 正文图, "assetFileIds"?: md 正文图 Files 引用 }] }`——1~8 篇一次接口建稿（微信多图文上限 8 篇）；清单内相对路径按清单所在目录解析；标题缺省取正文首个一级标题（`#`/`<h1>`），无则文件名；图片文件支持 png/jpg/jpeg/gif/webp（其他扩展本地即拒，MIME 由 CLI 按扩展名声明）；逐篇校验失败服务端 422 会指明第几篇哪个字段（CLI 映射为可读文案）；建稿后可用 `as wechatoa drafts update <media_id> --index <n>`（0 基篇目，默认第一篇）原地修改其中某一篇
- **多图文引用通道（先传后引用，大图/多图适用）**：大图或同图多篇复用场景，先 `as files upload` 上传拿 file_id（UUID），清单内 `"coverFileId": "<file_id>"` 引用封面、`"assetFileIds": ["<file_id>", ...]` 引用 md 正文图（与 MD 中 `assets/<文件名>` 引用按 Files 文件名对位；声明后该篇不再收集本地 assets/ 配图）——同一 file_id 可跨篇复用，建稿请求只提交正文和引用元数据（建稿 JSON 仍受请求体上限约束：多篇正文合计 2MiB）；本地图片槽位直传形态按各篇槽位逐项上传，同一文件跨篇复用不做去重。**单张图片有效上限 20MiB 且 ≤20MP**（>1MB/2MB 通道阈值的图必经压缩链，源输入硬限 20MiB、解码硬限 2000 万像素；本地文件与 Files 引用提交前都查，超限 CLI 即拒并给实际值——`as files` 传输上限 64MiB 不等于可建成上限）
- **草稿原地更新**：`as wechatoa drafts update <media_id> --title/--author/--digest/--source-url/--cover`——对已进草稿箱的草稿按**显式提供的字段**原地更新（未提供的字段不发送、保持微信侧现值；封面 `--cover` 上传新图或 `--thumb-media-id` 复用既有素材二选一）；多图文草稿按 `--index <n>` 指定篇目原地改（0 基，默认第一篇；越界服务端 422）；media_id 从 `as wechatoa drafts list` 拿。**读-改-写与回读口径**：`drafts get`（draft/get）返回的 content 会经微信侧 HTML 实体规范化（`&quot;`→`"`、自闭合标签空格），与首次建稿字节不完全相同但语义/样式等价——比对基线按解码后语义比对，勿按字节 diff 判"内容被改动"（服务端读-改-写已做实体解码，样式在整文章替换中保持）
- **HTML 直发与占位符格式**：`as wechatoa drafts create --file <html> --cover <图> --content-images <图...>`——正文 HTML 用 `<img data-wx-image src="本地引用">` 标记正文图（data-wx-image 为无值标记，src 为本地文件引用），按文档顺序与 `--content-images` 入参顺序对位替换为微信图床 URL；CLI 提交前本地预检占位符形态（缺 src、写成带值属性等错法即拒并附正确格式示例）；接近 20000 字符上限的长文建议改用 HTML 直发自行控制排版。长度口径：本地 HTML 文件长度不含图床 URL 替换膨胀（实测每图约 +120~170 字符、7 图约 +1.1k），临近 20000 上限时以服务端受理预警（含膨胀估算）与落库长度为准——建议直发稿本地控制在 18500 字符内留足余量
- **建稿幂等**：幂等键缺省按正文+账号+intent 确定性派生，同语义重跑自动同键恢复既有 submission（不重复建稿）；`--intent-id <新值>` 或显式 `--idempotency-key` 换新键；同键改内容会被拒绝，外发结果未知时不得换键重试
- 微信 `errcode=40007`（invalid media_id）= 草稿缺封面
- 连通性问题先 `as wechatoa accounts verify <id>`（IP 白名单/密钥错误有可读提示）
