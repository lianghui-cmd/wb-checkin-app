# WorkBuddy 签到（手机网页版）

手机上点一下就能给 WorkBuddy 账号池签到的网页。数据/触发都走 GitHub Actions（仓库 `lianghui-cmd/wb-checkin`），
**电脑不用开机**。

- 在线地址（GitHub Pages）：<https://lianghui-cmd.github.io/wb-checkin-app/>
- 安卓 APK（同一页面的 WebView 壳）：<https://github.com/lianghui-cmd/wb-checkin-app/releases/download/v1.0.0/WorkBuddy-Checkin-v1.0.apk>
- 可"添加到主屏幕"，图标+全屏，用起来像 App（PWA，不是 APK）
- 查看/修改 APK 工程：`D:\deepseekdate\wb-checkin-apk\`（`build.ps1` 一键构建）

## 第一次用：粘贴一个 GitHub 令牌

页面自身不带任何密钥（谁打开都只是一张空壳）；第一次打开会让你粘一个 **Fine-grained token**：

1. 打开 <https://github.com/settings/personal-access-tokens/new>（手机已登录 GitHub 即可）
2. **Token name**：`wb-checkin-phone`；**Expiration**：1 year 或 No expiration
3. **Repository access** → Only select repositories → 选 `wb-checkin`
4. **Permissions** → Repository permissions：
   - **Actions** → Read and write
   - **Contents** → Read-only
   - Metadata 会自动带上 Read-only
5. 点 **Generate token** → 复制 `github_pat_…` → 粘到页面 → 连接

令牌只存在这台手机浏览器的 localStorage 里，不会上传到别处；它只对 `wb-checkin` 这一个仓库有效。

## 页面能做什么

- 显示最近一次签到结果：今日进度（已签/总数）、剩余积分、每个账号 ✅/☑️/❌/🔒 + 积分
- 大按钮「立即签到」：调 GitHub API `workflow_dispatch` 触发云端签到，等运行完自动刷新结果
- 每 30 秒自动刷新；会显示当前运行的排队 / 进行中状态
- 右上角齿轮：更换令牌

## 不用它时

每天 **09:00 / 21:00（北京时间）** 的自动签到仍然由 `wb-checkin` 仓库的 schedule 负责，和这个页面无关。
也可以继续用 GitHub 的 Actions 页面手动 Run workflow。

## 文件

| 文件 | 说明 |
|---|---|
| `index.html` | 单页应用（无依赖，内联 CSS/JS） |
| `manifest.webmanifest` + `icon-*.png` | PWA 清单与图标（添加到主屏幕用） |

本地副本：`D:\deepseekdate\wb-checkin-app\`
