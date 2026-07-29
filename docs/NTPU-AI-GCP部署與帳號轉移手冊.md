# NTPU AI：GCP 部署、帳號轉移與維運手冊

最後更新：2026-07-29  
正式程式庫：<https://github.com/aintpu/aintpu>

本文件是目前唯一有效的部署與帳號轉移手冊。內容以新 GCP 專案
`aintpuai-fa4fc` 的實際部署結果為準，取代舊版 `gcp-deployment.md` 與含明碼
金鑰的帳號轉移手冊。

## 1. 常用連結

### 網站與原始碼

| 用途 | 連結 |
|---|---|
| 正式網址 | <https://ntpu.ai> |
| www 網址 | <https://www.ntpu.ai> |
| Cloud Run 暫時網址 | <https://ntpu-router-iahupo6pia-de.a.run.app> |
| GitHub repository | <https://github.com/aintpu/aintpu> |
| GitHub `main` | <https://github.com/aintpu/aintpu/tree/main> |
| GitHub commits | <https://github.com/aintpu/aintpu/commits/main> |

`ntpu.ai` 的 Google-managed SSL 憑證在 2026-07-29 最後檢查時仍為
`PROVISIONING`。憑證生效前請使用 Cloud Run 暫時網址。

### Google Cloud

| 用途 | 連結 |
|---|---|
| GCP 專案總覽 | <https://console.cloud.google.com/home/dashboard?project=aintpuai-fa4fc> |
| Billing | <https://console.cloud.google.com/billing/linkedaccount?project=aintpuai-fa4fc> |
| IAM | <https://console.cloud.google.com/iam-admin/iam?project=aintpuai-fa4fc> |
| 已啟用 API | <https://console.cloud.google.com/apis/dashboard?project=aintpuai-fa4fc> |
| Cloud Run | <https://console.cloud.google.com/run?project=aintpuai-fa4fc> |
| Router 服務 | <https://console.cloud.google.com/run/detail/asia-east1/ntpu-router/metrics?project=aintpuai-fa4fc> |
| LiteLLM 服務 | <https://console.cloud.google.com/run/detail/asia-east1/ntpu-litellm/metrics?project=aintpuai-fa4fc> |
| Router logs | <https://console.cloud.google.com/run/detail/asia-east1/ntpu-router/logs?project=aintpuai-fa4fc> |
| LiteLLM logs | <https://console.cloud.google.com/run/detail/asia-east1/ntpu-litellm/logs?project=aintpuai-fa4fc> |
| Cloud Build | <https://console.cloud.google.com/cloud-build/builds?project=aintpuai-fa4fc> |
| Artifact Registry | <https://console.cloud.google.com/artifacts?project=aintpuai-fa4fc> |
| Secret Manager | <https://console.cloud.google.com/security/secret-manager?project=aintpuai-fa4fc> |
| Firestore | <https://console.cloud.google.com/firestore/databases?project=aintpuai-fa4fc> |
| Storage bucket | <https://console.cloud.google.com/storage/browser/aintpuai-uploads?project=aintpuai-fa4fc> |
| Load Balancer | <https://console.cloud.google.com/net-services/loadbalancing/list/loadBalancers?project=aintpuai-fa4fc> |
| External IP | <https://console.cloud.google.com/networking/addresses/list?project=aintpuai-fa4fc> |
| SSL 憑證 | <https://console.cloud.google.com/net-security/sslcertificates/list?project=aintpuai-fa4fc> |
| Logs Explorer | <https://console.cloud.google.com/logs/query?project=aintpuai-fa4fc> |

### Firebase、DNS 與供應商

| 用途 | 連結 |
|---|---|
| Firebase 專案 | <https://console.firebase.google.com/project/aintpuai-fa4fc/overview> |
| Authentication 使用者 | <https://console.firebase.google.com/project/aintpuai-fa4fc/authentication/users> |
| Authentication 登入方式 | <https://console.firebase.google.com/project/aintpuai-fa4fc/authentication/providers> |
| Authentication Settings | <https://console.firebase.google.com/project/aintpuai-fa4fc/authentication/settings> |
| Authentication Templates | <https://console.firebase.google.com/project/aintpuai-fa4fc/authentication/emails> |
| Google Search Console | <https://search.google.com/search-console/welcome> |
| Cloudflare DNS | <https://dash.cloudflare.com/> |
| OpenRouter API Keys | <https://openrouter.ai/settings/keys> |
| OpenRouter Activity | <https://openrouter.ai/activity> |
| OpenRouter Credits | <https://openrouter.ai/settings/credits> |
| Google AI Studio Keys | <https://aistudio.google.com/api-keys> |
| OpenAI API Keys | <https://platform.openai.com/api-keys> |

### 官方操作文件

| 主題 | 連結 |
|---|---|
| Cloud Run 部署 | <https://cloud.google.com/run/docs/deploying> |
| Cloud Run 自訂網域方案 | <https://cloud.google.com/run/docs/mapping-custom-domains> |
| Load Balancer + Serverless NEG | <https://cloud.google.com/load-balancing/docs/https/setting-up-https-serverless> |
| Google-managed SSL 憑證 | <https://cloud.google.com/load-balancing/docs/ssl-certificates/google-managed-certs> |
| Secret Manager | <https://cloud.google.com/secret-manager/docs/overview> |
| Firebase Email Link | <https://firebase.google.com/docs/auth/web/email-link-auth> |
| Firebase 驗證信自訂網域 | <https://firebase.google.com/docs/auth/email-custom-domain> |
| OpenRouter Quickstart | <https://openrouter.ai/docs/quickstart> |
| Cloudflare Proxy status | <https://developers.cloudflare.com/dns/proxy-status/> |

## 2. 已採用的轉移方案

本次採用「在新帳號建立全新專案並重新部署」，不是把舊專案改 Owner。

| 項目 | 決定 |
|---|---|
| 新 GCP/Firebase Project ID | `aintpuai-fa4fc` |
| Project number | `495790502594` |
| 顯示名稱 | `aintpuai` |
| 主要管理帳號 | `aintpu@gmail.com` |
| Region | `asia-east1` |
| Billing | 已連結 |
| GitHub | `aintpu/aintpu` |
| 舊資料 | 不搬移 |
| 正式網域 | `ntpu.ai`、`www.ntpu.ai` |

不搬移的舊資料包括：

- Firebase Authentication 使用者。
- Firestore 對話、長期記憶、管理員與路由設定。
- 舊 GCS 使用者附件。

舊專案 `gen-lang-client-0302375476` 與 `ntpu-ai` 不會因新部署自動刪除。確認新站
穩定、帳單與資料都不再需要後，才由管理者手動停用或刪除舊資源。

## 3. 正式架構

```text
瀏覽器
  │
  │ HTTPS
  ▼
Global External Application Load Balancer
  │  ntpu.ai / www.ntpu.ai
  ▼
Cloud Run：ntpu-router（公開入口）
  ├─ 提供 frontend/index.html
  ├─ Firebase Email Link / 訪客模式
  ├─ Firestore 對話、記憶、設定、統計
  ├─ Cloud Storage 附件
  └─ Cloud Run IAM ID token + LiteLLM master key
          │
          ▼
Cloud Run：ntpu-litellm（不允許匿名）
          │
          ▼
OpenRouter
  ├─ Anthropic Claude
  ├─ Google Gemini
  └─ Mistral Judge
```

LiteLLM 是模型路由閘道，本身不收模型費用。模型用量目前付給 OpenRouter；
GCP 另外收 Cloud Run、Load Balancer、Build、Artifact Registry、Firestore 與
Storage 等基礎設施費用。若啟用 Whisper，語音轉文字費用付給 OpenAI。

## 4. 線上資源現況

### Cloud Run

| 服務 | Revision | 存取 | 設定 |
|---|---|---|---|
| `ntpu-router` | `ntpu-router-00002-m2d` | 公開 | 1 CPU、1 GiB、concurrency 40、max 10 |
| `ntpu-litellm` | `ntpu-litellm-00004-cxw` | 私有 | 1 CPU、2 GiB、concurrency 80、max 3 |

兩個服務都使用：

```text
ntpu-router@aintpuai-fa4fc.iam.gserviceaccount.com
```

LiteLLM 使用 1 GiB 時曾因啟動記憶體約 1.24 GiB 而失敗，因此正式設定不可降回
1 GiB。

### 儲存與映像

| 資源 | 名稱 |
|---|---|
| Artifact Registry | `asia-east1-docker.pkg.dev/aintpuai-fa4fc/ntpu-ai` |
| Router image | `.../ntpu-router:latest` |
| LiteLLM image | `.../litellm:latest` |
| GCS bucket | `gs://aintpuai-uploads` |
| Firestore | `(default)`，`asia-east1` |

### Load Balancer

| 元件 | 名稱／值 |
|---|---|
| Global static IP | `ntpu-web-ip` → `8.233.85.208` |
| Serverless NEG | `ntpu-router-neg` |
| Backend service | `ntpu-router-backend` |
| URL map | `ntpu-web-map` |
| SSL certificate | `ntpu-ai-cert` |
| HTTPS proxy | `ntpu-web-https-proxy` |
| Forwarding rule | `ntpu-web-https-rule`，TCP 443 |

目前尚未建立 TCP 80 到 HTTPS 的重新導向規則。

## 5. 登入、帳號與訪客模式

Firebase Authentication 已啟用 Email Link。前端允許寄送登入信，後端 `/me`
再強制檢查新帳號網域：

- `gm.ntpu.edu.tw`
- `ms.ntpu.edu.tw`
- `mail.ntpu.edu.tw`

Firebase Authorized Domains 已加入：

- `ntpu.ai`
- `www.ntpu.ai`
- Firebase 預設網域

Email Link 回跳網址使用 `location.origin + location.pathname`，因此從正式站
寄出的連結會回到正式站。同一瀏覽器會從 localStorage 取得信箱；若換裝置、
無痕模式或瀏覽器已清除資料，Firebase 為避免連結被他人冒用，仍可能要求再次
輸入信箱。

訪客模式不建立 Firebase 帳號、不寫入 Firestore，只保留瀏覽器當頁最近對話，
且停用附件、語音、搜尋、分享與長期記憶。訪客聊天限制為每分鐘 5 次。

## 6. 模型與金鑰

### 使用者可用的預設模型

| 級距 | Claude | Gemini |
|---|---|---|
| Small | Claude Haiku 4.5 | Gemini 3.1 Flash-Lite |
| Medium | Claude Sonnet 5 | Gemini 3.5 Flash |
| Large | Claude Opus 4.8 | Gemini 2.5 Pro |

內部另有：

- `judge-model`：Mistral Small，判斷難度與挑選級距。
- `memory-model`：Gemini 2.5 Flash，壓縮長期記憶。

上述 Claude、Gemini 與 Mistral 全部透過 `OPENROUTER_API_KEY` 呼叫。已移除
Grok、Gemma、Llama、NVIDIA NIM、免費模型與地端模型候選。

### Secret Manager

| Secret | 現況 |
|---|---|
| `LITELLM_MASTER_KEY` | 必要；Router 與 LiteLLM 使用 |
| `OPENROUTER_API_KEY` | 必要；所有文字模型使用 |
| `OPENAI_API_KEY` | 選填；Whisper 語音轉文字 |
| `GEMINI_API_KEY` | 已存在但目前未使用，可在確認穩定後刪除 |

不需要：

- `ANTHROPIC_API_KEY`
- `NVIDIA_NIM_API_KEY`
- `TAVILY_API_KEY`
- `LOCAL_LLM_API_KEY`
- `CF_ACCESS_CLIENT_ID`
- `CF_ACCESS_CLIENT_SECRET`
- `FIREBASE_SERVICE_ACCOUNT_B64`

正式 Cloud Run 使用 Application Default Credentials，不建立 Firebase 服務帳戶
JSON 私鑰。金鑰只能放 Secret Manager，不得貼入 Git、文件、聊天室或前端。

## 7. IAM

執行服務帳戶目前需要：

- `roles/datastore.user`
- `roles/firebaseauth.admin`
- `roles/storage.objectAdmin`
- `roles/secretmanager.secretAccessor`
- 對 `ntpu-litellm` 的 `roles/run.invoker`

Router 呼叫私有 LiteLLM 時：

1. `Authorization` 帶 LiteLLM master key。
2. `X-Serverless-Authorization` 帶 Cloud Run IAM ID token。

因此 LiteLLM 不需要公開給網際網路。

## 8. 從乾淨專案重建

### 8.1 CLI 與 API

```bash
gcloud auth login
gcloud config set project aintpuai-fa4fc
gcloud config set run/region asia-east1

gcloud services enable \
  run.googleapis.com \
  cloudbuild.googleapis.com \
  artifactregistry.googleapis.com \
  secretmanager.googleapis.com \
  firestore.googleapis.com \
  storage.googleapis.com \
  identitytoolkit.googleapis.com \
  iamcredentials.googleapis.com \
  compute.googleapis.com \
  certificatemanager.googleapis.com
```

### 8.2 Artifact Registry、Bucket 與服務帳戶

```bash
gcloud artifacts repositories create ntpu-ai \
  --repository-format=docker \
  --location=asia-east1

gcloud storage buckets create gs://aintpuai-uploads \
  --location=asia-east1 \
  --uniform-bucket-level-access

gcloud iam service-accounts create ntpu-router \
  --display-name="NTPU AI Router"
```

建立 Firestore `(default)` 時選 Native mode 與 `asia-east1`。再依第 7 節授權
服務帳戶。

### 8.3 建立 Secret

請優先在 [Secret Manager](https://console.cloud.google.com/security/secret-manager?project=aintpuai-fa4fc)
手動建立 Secret，避免值出現在命令歷史。名稱至少為：

```text
LITELLM_MASTER_KEY
OPENROUTER_API_KEY
```

需要語音功能時再建立 `OPENAI_API_KEY`。

## 9. 建置與部署

在 repository 根目錄執行：

```bash
gcloud builds submit --config=cloudbuild.litellm.yaml .
gcloud builds submit --config=cloudbuild.router.yaml .
```

### 9.1 部署私有 LiteLLM

```bash
gcloud run deploy ntpu-litellm \
  --image=asia-east1-docker.pkg.dev/aintpuai-fa4fc/ntpu-ai/litellm:latest \
  --region=asia-east1 \
  --port=4000 \
  --no-allow-unauthenticated \
  --service-account=ntpu-router@aintpuai-fa4fc.iam.gserviceaccount.com \
  --set-secrets=LITELLM_MASTER_KEY=LITELLM_MASTER_KEY:latest,OPENROUTER_API_KEY=OPENROUTER_API_KEY:latest \
  --cpu=1 \
  --memory=2Gi \
  --concurrency=80 \
  --min=0 \
  --max=3 \
  --timeout=300

gcloud run services add-iam-policy-binding ntpu-litellm \
  --region=asia-east1 \
  --member="serviceAccount:ntpu-router@aintpuai-fa4fc.iam.gserviceaccount.com" \
  --role="roles/run.invoker"
```

### 9.2 部署 Router

非機密環境變數集中在 `deploy/router.env.yaml`，避免 Windows 命令列把含逗號的
模型清單錯誤拆開。

```bash
gcloud run deploy ntpu-router \
  --image=asia-east1-docker.pkg.dev/aintpuai-fa4fc/ntpu-ai/ntpu-router:latest \
  --region=asia-east1 \
  --port=8000 \
  --allow-unauthenticated \
  --service-account=ntpu-router@aintpuai-fa4fc.iam.gserviceaccount.com \
  --env-vars-file=deploy/router.env.yaml \
  --set-secrets=LITELLM_MASTER_KEY=LITELLM_MASTER_KEY:latest,OPENAI_API_KEY=OPENAI_API_KEY:latest \
  --cpu=1 \
  --memory=1Gi \
  --concurrency=40 \
  --min=0 \
  --max=10 \
  --timeout=300
```

未啟用語音轉文字時，移除 `OPENAI_API_KEY` 的 Secret 綁定。

## 10. `ntpu.ai` DNS 與 SSL

Cloudflare DNS 必須保持：

| Type | Name | Content | Proxy |
|---|---|---|---|
| `A` | `@` | `8.233.85.208` | DNS only／灰雲 |
| `A` | `www` | `8.233.85.208` | DNS only／灰雲 |
| `TXT` | `@` | Google Search Console 驗證值 | DNS only |

在 Google-managed certificate 顯示 `ACTIVE` 前，不要開 Cloudflare 橘雲；
否則可能出現 Cloudflare `525 SSL handshake failed`，也可能妨礙憑證核發或續期。

查看狀態：

```bash
gcloud compute ssl-certificates describe ntpu-ai-cert \
  --global \
  --format="yaml(managed.status,managed.domainStatus)"
```

若瀏覽器仍使用舊 Cloudflare IP：

```powershell
ipconfig /flushdns
```

## 11. Firebase 驗證信

網站網域與驗證信寄件網域是不同設定。網站 SSL 完成不會自動改善垃圾信問題。

仍需在 Firebase Authentication → Templates 手動完成：

1. 修改 Email Link 標題與內文。
2. 設定自有寄件／動作連結網域。
3. 依 Firebase 畫面在 Cloudflare 加入 TXT、CNAME、SPF、DKIM。
4. 確認同一網域只有一筆 SPF；需要多家寄件服務時合併規則。
5. 建立 DMARC。
6. 寄信到 `gm.ntpu.edu.tw`、`ms.ntpu.edu.tw`、`mail.ntpu.edu.tw` 實測。
7. 若校方郵件仍固定進垃圾信，請校方郵件管理員加入寄件來源允許清單。

自訂寄件網域必須是自己能控制 DNS 的網域，例如 `ntpu.ai`；不能把個人 Gmail
地址當成可驗證的自訂寄件網域。自訂網域可改善品牌與驗證，但不能保證所有郵件
系統都不判定為垃圾信。

## 12. 驗證與故障排除

### 基本檢查

```bash
curl https://ntpu-router-iahupo6pia-de.a.run.app/health
```

預期：

```json
{"status":"ok"}
```

部署後至少測試：

- 訪客模式能收到 SSE 串流回答。
- Judge 能選 Claude 與 Gemini。
- Email Link 可寄出並回到相同網域。
- 三個 NTPU 郵件網域的新帳號能通過 `/me`。
- 不符合資格的新帳號會被拒絕。
- 登入後可讀寫 Firestore 對話。
- 附件可寫入 `aintpuai-uploads`。
- 管理員面板可讀寫路由設定。

### 常見錯誤

| 症狀 | 原因／處理 |
|---|---|
| LiteLLM revision 無法啟動 | 先看記憶體；正式設定需要 2 GiB |
| Router 連 `localhost:4000` | `LITELLM_BASE_URL` 未正確載入；使用 `deploy/router.env.yaml` |
| Gemini 429、prepayment depleted | 不要直連 AI Studio；目前已統一改走 OpenRouter |
| Cloudflare 525 | A 記錄改回 DNS only，等待 Google 憑證 `ACTIVE` |
| 系統暫時無法回應 | 查 Router 與 LiteLLM logs，確認 OpenRouter credits 與 Secret |
| Email Link 再次問信箱 | 連結換裝置／無痕／localStorage 已清除時屬 Firebase 安全行為 |

查看日誌：

```bash
gcloud run services logs read ntpu-router --region=asia-east1 --limit=100
gcloud run services logs read ntpu-litellm --region=asia-east1 --limit=100
```

## 13. 更新與回滾

更新：

```bash
git switch main
git pull --ff-only aintpu main
gcloud builds submit --config=cloudbuild.litellm.yaml .
gcloud builds submit --config=cloudbuild.router.yaml .
```

只修改後端／前端時可只重建 Router；只修改 `litellm_config.yaml` 時可只重建
LiteLLM。

查看 revision：

```bash
gcloud run revisions list --service=ntpu-router --region=asia-east1
gcloud run revisions list --service=ntpu-litellm --region=asia-east1
```

回滾：

```bash
gcloud run services update-traffic ntpu-router \
  --region=asia-east1 \
  --to-revisions=REVISION_NAME=100
```

目前映像使用 `latest` tag。後續應改成 commit SHA tag，才能精準回滾。

## 14. 尚需手動完成

- [ ] 等待 `ntpu-ai-cert` 對 `ntpu.ai`、`www.ntpu.ai` 變成 `ACTIVE`。
- [ ] 憑證生效後測試正式網址、Email Link 與長時間串流。
- [ ] 視需求建立 TCP 80 → HTTPS 重新導向。
- [ ] 完成 Firebase 驗證信標題、內文與自訂寄件網域。
- [ ] 設定 SPF、DKIM、DMARC，並測試三種學校信箱。
- [ ] 設定 GCP Budget alert、Cloud Monitoring 與錯誤告警。
- [ ] 在 OpenRouter 設定 credits、用量通知與金鑰 spending limit。
- [ ] 第一位正式管理員登入後完成管理員初始化。
- [ ] 新站穩定後，再決定是否停用舊 GCP/Firebase 專案。
- [ ] 清除 OneDrive 中舊明碼轉移手冊的版本歷史或回收筒副本。

## 15. 已知限制

1. Rate limiter 儲存在單一 Cloud Run instance 記憶體；多 instance 時限制不完全
   一致，未來應改用 Redis／Memorystore。
2. 映像目前使用 `latest`，revision 與 Git commit 尚未一對一綁定。
3. Router 使用一個 Uvicorn process；提高流量前需做壓力測試。
4. Firebase Web config 寫在前端 HTML。這不是私密金鑰，但應避免部署到錯誤專案。
5. `ntpu.ai` 生效後可將 Router ingress 改成
   `internal-and-cloud-load-balancing`，避免使用者繞過 Load Balancer；修改前需先
   完成正式網域與健康檢查。

## 16. 安全規則

- 不把 Secret 值放入 Markdown、Git、聊天室、前端或 Cloud Build YAML。
- 不產生 Firebase Admin JSON 私鑰；Cloud Run 使用綁定服務帳戶與 ADC。
- 新金鑰上線並驗證後，撤銷所有舊金鑰。
- 移除舊管理帳號前，先用新帳號實測 Billing、IAM、Cloud Run、Firebase、
  GitHub 與 DNS 管理權限。
- 刪除專案前先確認帳單、法規、稽核與資料保留需求。
