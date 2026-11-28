# ASCO & ESMO Guideline Updates（ASCO + ESMO 国际指南自动同步器）

通过 **OpenAlex Works & Content API** 与 **Europe PMC + NIH PMC Open Access S3 开放数据桶** 双通道，自动追踪并下载最新版公开获取（Open Access）的 **ASCO Clinical Practice / Living Guidelines** 与 **ESMO Clinical Practice / Living Guidelines / Express Updates** 官方 PDF，自动规范命名并投递至 Google Drive (`VeraMed_Library/00_Inbox/`)，供 VeraMed 共享文献库自动识别归档至 `02_Guidelines/`。

## 特点
- **100% 官方开放获取通道**：基于 OpenAlex 官方 API 与 NIH PMC AWS Open Data 公共桶，零登录、零 Cookie、零验证码。
- **双源发现 + 双通道下载**：合并 OpenAlex 与 Europe PMC 检索结果并按 DOI 去重；优先走 OpenAlex Content PDF，自动回退至 NIH PMC S3 原文 PDF。
- **精准指南过滤**：自动保留官方 Guideline、Living Guideline、Rapid Recommendation Update、Express Update、Pan-Asia Adapted Guideline 及联合指南（ASCO-SIO / ASCO-CAP / CSCO-ASCO 等），剔除勘误、读者来信、社论与观察性研究。
- **远程增量去重**：状态文件保存在 Google Drive `VeraMed_Library/.asco_esmo_state/manifest.json`，支持飞书卡片变更通知。

## GitHub Actions 自动化
见 [`.github/workflows/daily-asco-esmo-sync.yml`](.github/workflows/daily-asco-esmo-sync.yml)，默认每天北京时间 **06:30** 自动巡检。

需配置的 Secrets：
- `GDRIVE_TOKEN_JSON`：Google Drive OAuth 2.0 token JSON
- `OPENALEX_API_KEY`（强烈推荐，显著提升 ASCO/ESMO OA PDF 覆盖率）：OpenAlex API Key
- `FEISHU_WEBHOOK_URL`（可选）：飞书机器人 Webhook
- `FEISHU_SECRET`（可选）：飞书机器人签名密钥
