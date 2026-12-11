# AutoWonder 门户测试仓库

用于验证 GitHub Pages 发布配置，仓库保持 Private。

门户内容来自 [aliyun/alibabacloud-autowonder PR #45](https://github.com/aliyun/alibabacloud-autowonder/pull/45)，源提交为 `4ab6bc3b697361a165fe393063a703e84ae7d8a6`。仅包含门户 HTML、二维码图片、发布工作流和维护说明；页面内容与该提交一致，工作流的仓库限制改为本测试仓库。

## 当前状态

2026-12-11 尝试启用 GitHub Pages 时，GitHub 返回 HTTP 422：当前账号套餐不支持本私有仓库使用 Pages。网站尚未上线。此次准备提交使用 `[skip ci]`，避免在 Pages 尚未启用时运行发布任务。

## 启用与验证

1. 账号满足私有仓库 Pages 的条件后，在 Settings → Pages 选择 GitHub Actions。
2. 打开 Actions → Publish AutoWonder portal → Run workflow，选择 `main`。
3. 等待部署成功，再打开工作流给出的站点地址。

预计站点地址：<https://gzzzsGit.github.io/autowonder-portal-preview-20261211/>，部署成功前不可视为可用地址。

后续更改 `website/` 并推送到 `main` 会自动发布。详细维护说明见 [docs/portal.md](docs/portal.md)。
