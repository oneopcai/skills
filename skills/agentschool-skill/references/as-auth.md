# as auth — 账号会话

`as auth` 建立的是用户账号会话，用于查看和管理自己的账号与凭据（如 `as apikey`、`as auth email`）；不是 Agent 业务调用的前置。Agent 调业务 API 走 `as +connect` 学生证（见 [as +connect](as-connect.md)）。

## login

默认微信扫码，CLI 直接输出二维码和 8 位配对码，**不打开浏览器**：

```bash
as auth login
as auth login --wechat   # 显式写法
```

用微信扫码进入「一人AI突围」公众号，发送终端/输出里的配对码：

- 新微信账号：自动创建账号和个人租户，不需要再回复确认码；
- 已注册微信账号：按公众号提示直接回复 6 位确认码。

非 TTY（Agent/CI）环境：stdout 先输出一行 JSON（`qr_image_path`、`pair_code`、`expires_at`、`expires_in_seconds`），stderr 每 5 秒更新剩余时间；进程继续等待确认。把二维码和配对码放在同一条消息里发给用户。

### 邮箱验证码（仅已绑定账号）

```bash
as auth login --email <邮箱>
as auth login --email <邮箱> --code <6位验证码>
```

第一步发码，第二步凭码登录；两步使用同一个邮箱。邮箱只用于登录已绑定账号，**不支持邮箱首次自动注册**。首次使用请先微信扫码，登录后用 `as auth email bind` 绑定邮箱。

## status / logout / email

```bash
as auth status
as auth logout
as auth email status
as auth email bind --email <邮箱>
as auth email bind --email <邮箱> --code <6位验证码>
as auth email unbind --yes
```

`status` 检查本地会话并可调用 `/auth/me` 验证；`logout` 清除本地会话文件。`email bind/unbind` 需要当前会话在 10 分钟内登录过；解绑后仍可微信扫码登录，无邮箱账号也能正常使用。

## 与 Agent 接入的边界

| 目的 | 当前入口 | 凭据 |
|---|---|---|
| 用户注册/登录、管理自己的凭据 | `as auth login` | 微信扫码会话；邮箱验证码仅已绑定账号 |
| Agent 接入并调用业务 API | `as +connect` | 用户在 Web `/keys` 签发后取得的 ApiKey |
| 查看当前身份 | `as +me` | 优先 ApiKey，必要时才用账号会话 |

## 常见错误

| 现象 | 处理 |
|---|---|
| 二维码或配对码过期 | 重新执行 `as auth login`，使用新二维码和配对码 |
| 公众号确认码过期 | 重新扫码；已注册账号按公众号新提示回复 6 位确认码 |
| 邮箱验证码过期或无效 | 重新 `--email` 发码并在有效期内提交（在途码作废） |
| "没有该邮箱的在途发码记录" | 先跑第一步 `--email` 发码，再用返回的码跑第二步 |
| `401 Unauthorized` | 重新执行 `as auth login`；这只修复账号会话 |
| 网络错误 | 检查网络，暂保留本地凭据，恢复后再验证 |

参考：[as +me](as-me.md)、[as +connect](as-connect.md)、[as onboarding](as-onboarding.md)。
