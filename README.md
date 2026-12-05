# hermes-oauth-pages

本 README 供页面维护者了解 Google OAuth 应用 **hermes-backup** 的公开页面（主页 / 隐私政策 / 服务条款）、在线地址及修改后的复查方式。这些静态页面用于 Google Cloud Branding 审核，不包含备份程序或 OAuth 授权实现。

当前限制（2026-12-01）：关联 Google 账号已被封且未找回；应用发布、Branding / Cloud Console 操作及 rclone 授权当前不可执行，所有 Google 侧动作保持停止。公开页面保留，仍可独立维护和复查。

## 在线地址（GitHub Pages）

| 页面文件 | URL |
|---|---|
| [主页](index.html) | https://blauhoss1982-code.github.io/ |
| [隐私政策](privacy.html) | https://blauhoss1982-code.github.io/privacy.html |
| [服务条款](terms.html) | https://blauhoss1982-code.github.io/terms.html |

远端 = `github.com/blauhoss1982-code/blauhoss1982-code.github.io`（public，Pages 源 = `master` / `/`）。

## 改页面的流程

在工作分支修改上表对应的 HTML → commit / push 工作分支 → 创建以 `master` 为目标的 PR。PR 合入 `master` 后由 GitHub Pages 自动重建。

修改后先在浏览器打开本地 HTML，检查标题、正文和页面间链接；部署完成后，在仓库根目录用 PowerShell 检查公开地址：

```powershell
@(
  'https://blauhoss1982-code.github.io/'
  'https://blauhoss1982-code.github.io/privacy.html'
  'https://blauhoss1982-code.github.io/terms.html'
) | ForEach-Object {
  Write-Host -NoNewline "$_ -> "
  curl.exe -s -o NUL -w '%{http_code}\n' -m 15 $_
}
```

三个地址均应返回 `200`；再打开线上页面，确认内容已更新、主页上的隐私政策和服务条款链接可用。请求失败时记录为「未验证 / 网络不可达」，不要据此认定部署成功。
