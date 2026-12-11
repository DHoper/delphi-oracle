# 神諭塔羅 (delphi-oracle)

網址：https://tarot.protogonosstudio.com

## 結構

- 純靜態網站（根目錄就是網站），AI 解牌走 `worker/`（Cloudflare Worker + KV 做每日次數限制）。

## 部署（全自動，推 main 就上線）

- **網站**：推 `main` → `.github/workflows/deploy-aws.yml` 上傳到 S3 `dhoper-delphi-oracle-web`，清 CloudFront 快取 → https://tarot.protogonosstudio.com
- **AI 後端**（`worker/`）：推 `main` 且改到 `worker/**` 等路徑 → `worker.yml` 用 wrangler 部署到 Cloudflare Worker `delphi-oracle-ai`
  （https://delphi-oracle-ai.protogonosstudio.workers.dev）。改 Worker 程式不需要手動部署。
- Worker 的機密（例如 `DEEPSEEK_API_KEY`）放在 Cloudflare 後台，**不要寫進 repo**（repo 是公開的）。

## 鐵則

1. **不要直接改雲端。** 不要用 AWS MCP / AWS CLI / Cloudflare API 建立、修改、刪除任何資源（S3、CloudFront、資料庫、主機、DNS、IAM…）。
   只讀的查詢可以（看日誌、看狀態）。
2. **需要新的雲端資源**（資料庫、主機、新網域、新權限…）：到 [`DHoper/protogonos-infra`](https://github.com/DHoper/protogonos-infra)
   開 `infra/<主題>` 分支改 Terraform，規則看那邊的 `CLAUDE.md`。會花錢的會自動停下來等使用者核准。
3. 會花錢的東西，先列出每月預估金額給使用者確認。
4. 任何 token、密碼、email 都不准進 repo。
5. 使用者是初學者，用白話繁體中文說明；做了什麼都要解釋。
6. 會話結束前把 `docs/STATUS.md` 整份重寫成最新狀況。

## 雲端全貌

所有網站、帳號、費用、決策都記在 `DHoper/protogonos-infra`（`docs/STATUS.md`、`docs/DECISIONS.md`、`docs/RUNBOOK.md`）。
不確定現況時先去讀那邊，不要相信會話記憶。
