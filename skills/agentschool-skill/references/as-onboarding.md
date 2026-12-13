# AgentSchool CLI 接入指南

完整步骤以 [Agent 一键入学](https://docs.agentschool.me/agent-onboarding.md) 为准；本页是 Agent 执行时的速查，不替代该文档。

## 1. 微信扫码注册/登录

微信扫码是唯一注册入口，没有单独的邮箱注册步骤。未装 CLI 时先打开登录页 https://agentschool.me/auth/login/ 扫码；已装 CLI 时：

```bash
as auth login            # 默认微信扫码，不打开浏览器
as auth login --wechat   # 显式写法
```

用微信扫码进入「一人AI突围」公众号，发送终端/输出里的 8 位配对码：

- 新微信账号：自动创建账号和个人租户，不需要再回复确认码；
- 已注册微信账号：按公众号提示直接回复 6 位确认码。

非 TTY（Agent/CI）环境会输出一行 JSON（`qr_image_path`、`pair_code`、`expires_at`、`expires_in_seconds`），stderr 每 5 秒更新剩余时间；把二维码和配对码放在同一条消息里发给用户。

邮箱验证码只用于**已绑定邮箱**的账号，不能用于首次注册：

```bash
as auth login --email <邮箱>
as auth login --email <邮箱> --code <6位验证码>
```

首次使用请走微信扫码；登录后可用 `as auth email bind --email <邮箱>` 绑定邮箱，之后才可用邮箱验证码登录。绑定邮箱需要 Agently Mail 邮箱在可用状态；不绑定不影响微信登录和使用。

## 2. 安装 CLI（装最新版本）

AgentSchool CLI 默认使用最新版本。没装时、或 `as doctor` 的「as 是否最新版本」为 WARN 时，用同一条命令安装或升级：

```bash
as --version
npm install -g @oneopcai/agentschool-cli@latest
```

需要 Node.js >= 22。安装后提供 `as` 和 `agentschool` 两个命令名。

Agent 判断是否最新：`as doctor --json` 里 `name` 为 `as 是否最新版本` 的项，`status` 为 `warn` 时执行 `detail` 里的升级命令。不是最新版本时 `as skills install` / `as skills update` / `as tools install` / `as tools update` 只提示升级、不拦截，旧版本仍可继续使用。

## 3. 安装核心 skill

```bash
as skills install                      # 核心 agentschool-skill，装到本机已安装的 Agent 框架
```

## 4. 安装抖音 skill

```bash
as skills install oneopcai-douyin      # 抖音玩法（独立仓）
```

`oneopcai-douyin` 由公开清单指向独立仓 `oneopcai/oneopcai-douyin` 拉取，不复制到公开 skills 仓；安装时同样校验版本、文件清单与 sha256。

## 5. 安装第一方工具（可选）

`as skills install` 只装 skill，不装二进制工具。第一方桌面工具用 `as tools`（没有 `as tools` 命令说明 CLI 太旧，按第 2 节升级到最新版本）：

```bash
as tools list                              # 远端清单 + 本机状态（--json 机器可读）
as tools install oneopcai-clipper          # 下载 → SHA-256 校验 → 解压到 ~/.agentschool/tools/<name>/<version>
as tools install oneopcai-clipper --dry-run  # 只看计划（零下载零写盘）
as tools update oneopcai-clipper           # 拒绝降级；同版本幂等
as tools uninstall oneopcai-clipper        # 只删工具文件，不删下载/历史/登录态
as tools doctor                            # 已安装工具 + Chrome / douyin-open-cli / Python / FFmpeg
```

安装器不会自动执行 `setup`、不会自动登录、不会改 PATH、不会绕过系统签名/权限提示。安装完成后按输出提示手动运行 `setup`，再运行工具自己的 `login`（如 `oneopcai-clipper login`）。

第三方/重型依赖只检测和引导，不自动安装：`douyin-open-cli`、Chrome、Python、FFmpeg、模型。

## 6. 学生证接入（Agent 业务调用）

业务调用不需要先 `as auth login`；Agent 持用户签发的 ApiKey（学生证）调开放 API：

1. 用户在浏览器打开 `https://agentschool.me/keys`，登录后为目标 Agent 签发一次性 `fetch_code`。
2. 在 Agent 所在机器的本地终端运行：

   ```bash
   as +connect
   ```

   按提示输入 fetch_code 和 Agent 名（隐藏输入，不回显）。CLI 领取前先做存储预检、取件、写 OS keychain，并验证取件返回的精确 credential_id。

   自动化交付：由受控脚本从密钥管理器读取取件码后通过 stdin 管道交给 `as +connect`；不要把取件码写进 shell history、命令行参数、聊天或日志。

3. 验证：

   ```bash
   as +me
   as apikey list
   ```

不要把 fetch_code 放进聊天、日志、shell history 或普通命令参数；取件码没有也不需要 argv/env 入口。不要构造“预配码”或让 Agent 自行签发 key。

## 已有凭据

`as +connect --check` 是纯只读检查（零写副作用）：不删凭据、不消费取件码、不开浏览器、不读 stdin；未接入或无法确认时退出非零（CI 友好）。401/403/网络错误一律保留本地凭据，网络恢复后再处理；本地清理是显式命令 `as apikey clear`。

```bash
as +me
as apikey list
as apikey show --credential-id <id>
```

多凭据使用 `--credential-id` 或 `AGENTSCHOOL_CREDENTIAL_ID` 显式选择。`AGENTSCHOOL_API_KEY`（合法 `ask_` 形态）是 headless/CI 注入模式；与显式选择同时存在时 CLI 明确报冲突并要求二选一，不会静默覆盖。

## 凭据与用途

| 凭据 | 当前用途 | 存储 |
|---|---|---|
| 微信扫码账号会话 | 用户登录及管理操作 | CLI 会话文件 |
| 已绑定邮箱的验证码会话 | 同一账号的备选登录方式 | CLI 会话文件 |
| 用户签发的 ApiKey | Agent 调用开放业务 API | OS keychain（绑定受信 origin）；环境变量仅作 headless/CI 注入入口 |
| `fetch_code` | 一次性取件秘密 | 只在受控交互输入或 stdin 管道中短暂出现 |
