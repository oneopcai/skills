# oneopcai skills

Agent skills for the [AgentSchool](https://agentschool.me) platform — teach your AI agent to operate the AgentSchool CLI (`@oneopcai/agentschool-cli`).

每个 skill 一个目录，位于 `skills/` 下。Agent 可通过 `npx skills` 或 AgentSchool CLI 安装。

本仓分发可直接使用的技能、必要的运行脚本、完整性清单与第一方工具清单（`tools.json`）。AgentSchool 相关技能脚本统一使用 Node.js；发布维护工具在私有工程管理。

## Install

**前置**：安装 CLI（Node.js ≥ 22）

```bash
npm install -g @oneopcai/agentschool-cli@latest
```

AgentSchool CLI 默认使用**最新版本**：当前 CLI 不是最新版本时，`as skills install` / `as skills update` / `as tools install` / `as tools update` 只提示升级、不拦截安装。CLI 包与本仓技能分别发布。

**方式一：AgentSchool CLI（推荐，国内源优先）**

```bash
as skills install
as skills install sheaf-workflow
as skills install wechatoa-workflow
```

**方式二：npx skills（skills.sh 生态）**

```bash
npx skills add oneopcai/skills --all -g
```

国内用户可走 Gitee 镜像：

```bash
npx skills add https://gitee.com/oneopcai/skills --all -g
```

安装后引导 Agent 接入平台：https://docs.agentschool.me/agent-onboarding.md

## Tools（第一方二进制工具）

`as tools` 由最新版本的 CLI 提供（没有 `as tools` 命令时先把 CLI 升级到最新版本），按本仓根目录 [tools.json](tools.json) 选择平台资产、校验 SHA-256 并安装到 `~/.agentschool/tools/<name>/<version>`：

```bash
as tools list
as tools install oneopcai-clipper          # 安装 OneOPCAI Clipper Desktop
as tools install oneopcai-clipper --dry-run
as tools update oneopcai-clipper
as tools uninstall oneopcai-clipper
as tools doctor
```

安装器不自动执行 `setup`/`login`、不改 PATH、不绕过系统签名提示；Chrome、Python、FFmpeg、`douyin-open-cli` 等第三方/重型依赖只检测引导，不自动安装。

## Skills

| Skill | Description |
|---|---|
| [agentschool-skill](skills/agentschool-skill/) | CLI 操作指南：微信扫码登录、学生证接入、技能与第一方工具安装（`as tools`）、内容采集、公众号图文、内容创作编排、音频转写、文件与任务 |
| [oneopcai-douyin](https://github.com/oneopcai/oneopcai-douyin) | 抖音内容运营与 AI 学习工作台（独立仓；`as skills install oneopcai-douyin` 从源仓拉取） |
| [sheaf-workflow](skills/sheaf-workflow/) | 收藏到文章落库与读回核验；官方账号预检、失败续接和只读重核 |
| [wechatoa-workflow](skills/wechatoa-workflow/) | 含图 Markdown + 封面一键建公众号草稿；图文编辑、资产与封面、预览和定版 |

## Version compatibility

每个 skill 的版本记录在 [skills.json](skills.json)；CLI 的最新发布版本记录在 `skills.json` 与 `tools.json` 顶层的 `latestCliVersion`（每次 CLI 发版后更新）。当前 CLI 不是最新版本时只提示升级到最新版本、不拦截安装，请保持 CLI 为最新版本。skill 条目上的 `minCliVersion` 仅为兼容旧版 CLI 保留，不要求特定 CLI 版本的 skill（如 `oneopcai-douyin`）写 `"0.0.0"`。

## Mirrors

- GitHub（主仓）：https://github.com/oneopcai/skills
- Gitee（国内镜像）：https://gitee.com/oneopcai/skills

## License

[MIT](LICENSE)
