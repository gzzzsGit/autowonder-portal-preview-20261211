# AutoWonder 门户测试仓库

用于验证 GitHub Pages 发布配置的公开测试仓库。

网站入口：<https://gzzzsgit.github.io/autowonder-portal-preview-20261211/>。

门户内容来自 [aliyun/alibabacloud-autowonder PR #45](https://github.com/aliyun/alibabacloud-autowonder/pull/45)，源提交为 `4ab6bc3b697361a165fe393063a703e84ae7d8a6`。仅包含门户 HTML、二维码图片、发布工作流和维护说明；页面内容与该提交一致，工作流的仓库限制改为本测试仓库。

## 发布与维护

Pages 已配置为 GitHub Actions，启用了 HTTPS。发布状态见 [Publish AutoWonder portal](https://github.com/gzzzsGit/autowonder-portal-preview-20261211/actions/workflows/pages.yml)。

1. 更改 `website/` 并推送到 `main`，自动触发发布。
2. 需要手动发布时，打开 Actions → Publish AutoWonder portal → Run workflow，选择 `main`。
3. 等待部署成功后，打开上方网站入口验证。

详细维护说明见 [docs/portal.md](docs/portal.md)。
