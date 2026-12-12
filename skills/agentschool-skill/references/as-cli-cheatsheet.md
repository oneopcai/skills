# as CLI 速查


## 凭据与身份

| 命令 | 用途 |
|---|---|
| `as +connect` | 检查 env/keychain；缺少时引导 Web `/keys` 取件并写 keychain，再验证 |
| `as +connect --check` | 纯只读检查（零写副作用）；未接入/无法确认时退出码 1 |
| `printf '<取件码>' \| as +connect` | 自动化受控交付：取件秘密经 stdin 管道，不进 argv/进程列表 |
| `as +me` | 调 `/auth/me` 查看身份与学生证元数据 |
| `as apikey list/show` | 查看非秘密本地索引和服务端验证 |
| `as apikey clear` | 清理本地凭据，不影响服务端 |
| `as apikey use <id>` | 设默认凭据（多凭据日常零参数；短前缀可用） |
| `as auth login/status/logout` | 账号会话：默认微信扫码（二维码 + 8 位配对码，不打开浏览器）；邮箱验证码仅已绑定账号（`--email`/`--code` 两步流） |
| `as auth email status/bind/unbind` | 邮箱绑定/换绑/解绑（登录后 10 分钟内；解绑后仍可微信扫码） |

多凭据：`as apikey use <id>` 设默认（日常命令零参数）；临时切换 `AGENTSCHOOL_CREDENTIAL_ID`。吊销/轮换等人工操作在 Web /keys。`AGENTSCHOOL_API_KEY`（合法 `ask_` 形态）是 headless/CI 注入模式；与显式选择同时存在时明确报冲突，不静默覆盖。keychain 凭据绑定受信 origin，切换环境不自动复用。

## 公众号图文与内容编排

| 命令 | 用途 |
|---|---|
| `as wechatoa drafts create <md> --cover <图> [--template <名>] [--assets <文章根>]` | 一键创建草稿（封面必传——微信硬性要求无兜底；服务端模板渲染+自动压缩） |
| `as wechatoa drafts create --file <html> --cover <图> [--content-images <图...>]` | HTML 直发创建草稿（与 `<md>` 互斥；正文图按 `data-wx-image` 占位符顺序对位；超 2MB 自动压缩） |
| `as wechatoa article import <md> --assets <文章根> [--force]` | MD+配图建文章分步入口（同内容重复 import 复用，`--force` 新建） |
| `as wechatoa article prepare/preview/draft` | 压缩配图定版 revision → 本地预览 → 创建草稿（幂等键确定性派生，中断重跑同命令即重放） |
| `as wechatoa article draft <rid> --cover <图>` | 从定版 revision 创建草稿（内部走统一端点；封面必传） |
| `as wechatoa template list` | 查看全部可选模板（系统模板 ◆ + 我的模板 ★） |
| `as wechatoa template save/delete/default` | 自定义模板管理 |
| `as sheaf` | 内容创作编排：captures/sources/accounts(+profiles)/topics/projects/master/variants/assets/deliveries（+skills 辅助）|

配图/封面超 2MB 不再是调用方约束：服务端 image 链自动压缩（正文 wechat-content / 封面 wechat-cover 预设，预算均 1.8MB）；压缩服务不可达/压缩失败按 503/502 报错，凭据链未放行（workload grant 缺失）按 403 报错——均不静默降级。

`drafts create --file --content-images` 的占位符格式：正文 HTML 中 `<img data-wx-image src="本地引用">`（data-wx-image 为无值标记，src 为本地文件引用），服务端按 `data-wx-image` 标记的文档顺序与 `--content-images` 入参顺序一一对应替换为微信图床 URL；CLI 提交前本地预检，占位符缺 src、写成带值属性等错法即拒并附正确格式示例。接近 20000 字符上限的长文建议改用 HTML 直发模式自行控制排版。

多图文创建草稿：`as wechatoa drafts create --articles <清单.json>`——清单 `{ "template"?, "articles": [{ "file": "a.md|a.html", "cover"|"coverFileId"|"thumbMediaId"（三选一）, "title"?, "digest"?, "contentImages"?（html）, "assetFileIds"?（md 引用图） }] }`，1~8 篇一次接口建稿（微信多图文上限 8 篇），封面逐篇声明、相对路径按清单所在目录解析，图片文件支持 png/jpg/jpeg/gif/webp（未知扩展本地即拒）；单篇模式（`<md>`/`--file` + `--cover`）行为不变。建稿后可 `as wechatoa drafts update <media_id> --index <n>`（0 基，默认第一篇）原地修改其中某一篇。大图/多图清单走**引用通道**：`coverFileId`（Files 引用封面）与 `assetFileIds`（md 正文图引用，与 MD 中 `assets/<文件名>` 按 Files 文件名对位）填 `as files` 上传所得 file_id（UUID）——先传后引用，同一 file_id 可跨篇复用，建稿请求只提交正文和引用元数据（建稿 JSON 仍受请求体上限约束：多篇正文合计 2MiB）；本地图片槽位直传形态按各篇槽位逐项上传，同一文件跨篇复用不做去重；单张图片有效上限 20MiB 且 ≤20MP（压缩链硬限，超限本地即拒并给实际值；Files 传输上限 64MiB 不等于可建成上限）。

HTML 直发长度口径：本地 HTML 文件长度不含图床 URL 替换膨胀（实测每图约 +120~170 字符、7 图约 +1.1k）；临近 20000 上限时以服务端受理预警（含膨胀估算）与落库长度为准，建议直发稿本地控制在 18500 字符内留足余量。

drafts create/article draft 幂等键缺省确定性派生（同语义重跑自动同键恢复既有 submission，不重复建稿）；`--intent-id <新值>` 换新键或 `--idempotency-key` 显式指定；同键改内容会被拒绝，外发结果未知时不得换键重试。

## 认证头

业务请求（ApiKey/学生证）固定使用 `X-Api-Key: ask_...`。`Authorization: Bearer` 槽位只属于会话 access token，不要把 ApiKey 填入 Bearer，也不要把 ApiKey 当 OAuth access token 申请 refresh。不要附加已退役的 `X-Device-Id`。

## 安全边界

- fetch_code 是一次性秘密，不能进入聊天、日志、shell history 或普通自动化参数。
- 完整 ApiKey 只由取件响应进入 OS keychain；命令输出只显示掩码。
- CLI 不做本地权限判定，不读取用户真实 keychain 明文。
- 401/403/网络错误时先保留凭据并报告；不要因暂时无法验证而删除。

账号会话由 OAuth2 授权链签发（默认微信扫码；邮箱验证码仅已绑定账号）；第三方委托与 `client_credentials` 仍是架构目标，当前不提供其教程。


| `as wechatoa article list/get` | 文章只读查询：列表（total 可 null）/详情（标题/版本/资产 logicalPath+sourceSha256/封面+本地实算正文 sha256） |
