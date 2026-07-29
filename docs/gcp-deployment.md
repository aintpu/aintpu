# NTPU AI：GCP 部署整合指南

本文件整合目前 `main` 分支中與 GCP、Firebase、Firestore、Cloud Storage、
Cloud Build、Artifact Registry 及 Cloud Run 有關的部署設定。

> 文件依據目前倉庫內容整理。這台開發環境未安裝 `gcloud`，因此無法核對
> GCP Console 上現有 Cloud Run revision、CPU／記憶體、服務帳戶、Secret
> Manager 綁定及自訂網域。正式更新服務前，請先依「部署前核對」章節比對線上設定。

## 1. 目前架構

```text
瀏覽器
  │
  │ HTTPS / Firebase ID token
  ▼
Cloud Run：Router Backend
  ├─ 提供 frontend/index.html
  ├─ 驗證 Firebase Authentication token
  ├─ 讀寫 Firestore 對話、設定與統計
  ├─ 讀寫 Cloud Storage 附件
  └─ 呼叫 LiteLLM
          │
          ▼
Cloud Run：LiteLLM Proxy
  ├─ Anthropic
  ├─ Gemini
  ├─ OpenRouter
  ├─ NVIDIA NIM
  └─ 選填：經 Cloudflare Tunnel 呼叫地端模型
```

倉庫中已有兩個映像建置檔：

- `cloudbuild.router.yaml`：建置 Router 映像。
- `cloudbuild.litellm.yaml`：建置 LiteLLM 映像。

目前寫死在建置檔中的 GCP 資訊：

| 項目 | 值 |
|---|---|
| Project ID | `gen-lang-client-0302375476` |
| Region | `asia-east1` |
| Router image | `asia-east1-docker.pkg.dev/gen-lang-client-0302375476/cloud-run-source-deploy/ntpu-router:latest` |
| LiteLLM image | `asia-east1-docker.pkg.dev/gen-lang-client-0302375476/ntpu-ai/litellm:latest` |

## 2. 部署前需求

本機需安裝並登入 Google Cloud CLI：

```bash
gcloud auth login
gcloud auth application-default login
gcloud config set project gen-lang-client-0302375476
gcloud config set run/region asia-east1
```

啟用必要 API：

```bash
gcloud services enable \
  run.googleapis.com \
  cloudbuild.googleapis.com \
  artifactregistry.googleapis.com \
  secretmanager.googleapis.com \
  firestore.googleapis.com \
  storage.googleapis.com \
  identitytoolkit.googleapis.com
```

確認 Artifact Registry repository 存在：

```bash
gcloud artifacts repositories list --location=asia-east1
```

目前建置檔會使用：

- Router：`cloud-run-source-deploy`
- LiteLLM：`ntpu-ai`

如 repository 尚未建立：

```bash
gcloud artifacts repositories create cloud-run-source-deploy \
  --repository-format=docker \
  --location=asia-east1

gcloud artifacts repositories create ntpu-ai \
  --repository-format=docker \
  --location=asia-east1
```

## 3. Firebase 與資料服務

### 3.1 Firebase Authentication

目前前端使用 Firebase Email Link 無密碼登入。請在 Firebase Console 完成：

1. Authentication → Sign-in method。
2. 啟用 Email/Password。
3. 啟用 Email link（passwordless sign-in）。
4. Authentication → Settings → Authorized domains，加入正式 Cloud Run
   或自訂網域。
5. Authentication → Templates，設定登入信件標題、內容、語言及寄件網域。

前端 Firebase Web 設定位於 `frontend/index.html`。若更換 Firebase project，
必須同步更新其中的：

- `apiKey`
- `authDomain`
- `projectId`
- `storageBucket`
- `messagingSenderId`
- `appId`

### 3.2 Firestore

建立 Firestore database，建議選擇與 Cloud Run 相近的區域。系統會使用：

- `users/{uid}`
- `users/{uid}/sessions/{session_id}`
- 路由設定、使用量統計及首次管理員旗標等集合

後端透過 Firebase Admin SDK 存取 Firestore，不應把服務帳戶 JSON 提交到 Git。

### 3.3 Cloud Storage

預設 bucket 名稱：

```text
ntpu-ai-uploads
```

如尚未建立：

```bash
gcloud storage buckets create gs://ntpu-ai-uploads \
  --location=asia-east1 \
  --uniform-bucket-level-access
```

上傳物件使用 `uploads/{uid}/` 路徑。Router Cloud Run 服務帳戶至少需要對
該 bucket 具備物件讀寫權限。

## 4. 服務帳戶與 IAM

建議為 Router 建立獨立服務帳戶：

```bash
gcloud iam service-accounts create ntpu-router \
  --display-name="NTPU AI Router"
```

授予必要權限；實際角色應依組織政策採最小權限調整：

```bash
gcloud projects add-iam-policy-binding gen-lang-client-0302375476 \
  --member="serviceAccount:ntpu-router@gen-lang-client-0302375476.iam.gserviceaccount.com" \
  --role="roles/datastore.user"

gcloud storage buckets add-iam-policy-binding gs://ntpu-ai-uploads \
  --member="serviceAccount:ntpu-router@gen-lang-client-0302375476.iam.gserviceaccount.com" \
  --role="roles/storage.objectAdmin"
```

目前程式透過 `FIREBASE_SERVICE_ACCOUNT_B64` 載入 Firebase Admin 憑證。
建議將其存入 Secret Manager，不要放在 `.env`、Cloud Build YAML 或 Git：

```bash
base64 -w 0 firebase-service-account.json > firebase-service-account.b64

gcloud secrets create FIREBASE_SERVICE_ACCOUNT_B64 \
  --data-file=firebase-service-account.b64
```

Windows PowerShell 可用：

```powershell
[Convert]::ToBase64String(
  [IO.File]::ReadAllBytes("firebase-service-account.json")
) | gcloud secrets create FIREBASE_SERVICE_ACCOUNT_B64 --data-file=-
```

建立完成後，刪除本機產生的 Base64 暫存檔。長期建議再將程式改為直接使用
Cloud Run Application Default Credentials，取消服務帳戶 JSON 金鑰。

## 5. Secret Manager

至少應建立下列 secrets：

| Secret | 使用服務 | 必要性 |
|---|---|---|
| `LITELLM_MASTER_KEY` | Router、LiteLLM | 必要 |
| `FIREBASE_SERVICE_ACCOUNT_B64` | Router | 正式登入與 Firestore 必要 |
| `ANTHROPIC_API_KEY` | LiteLLM | 使用 Claude 時必要 |
| `GEMINI_API_KEY` | LiteLLM | 使用 Gemini 時必要 |
| `OPENROUTER_API_KEY` | LiteLLM | Judge／OpenRouter 模型必要 |
| `NVIDIA_NIM_API_KEY` | LiteLLM | 使用 NVIDIA 模型時必要 |
| `TAVILY_API_KEY` | Router | 啟用網路搜尋時必要 |
| `OPENAI_API_KEY` | Router | 啟用語音轉文字時必要 |
| `LOCAL_LLM_API_KEY` | Router | 使用地端模型時選填 |
| `CF_ACCESS_CLIENT_ID` | Router | Cloudflare Access 時選填 |
| `CF_ACCESS_CLIENT_SECRET` | Router | Cloudflare Access 時選填 |

建立 secret 的通用方式：

```bash
printf '%s' '實際值' | \
  gcloud secrets create SECRET_NAME --data-file=-
```

若 secret 已存在，新增版本：

```bash
printf '%s' '新值' | \
  gcloud secrets versions add SECRET_NAME --data-file=-
```

讓 Cloud Run 服務帳戶讀取 secrets：

```bash
gcloud projects add-iam-policy-binding gen-lang-client-0302375476 \
  --member="serviceAccount:ntpu-router@gen-lang-client-0302375476.iam.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"
```

正式操作時可針對單一 secret 授權，權限會比 project-wide binding 更小。

## 6. 建置映像

在 repository 根目錄執行：

```bash
gcloud builds submit --config=cloudbuild.litellm.yaml .
gcloud builds submit --config=cloudbuild.router.yaml .
```

建置完成後確認映像：

```bash
gcloud artifacts docker images list \
  asia-east1-docker.pkg.dev/gen-lang-client-0302375476/ntpu-ai

gcloud artifacts docker images list \
  asia-east1-docker.pkg.dev/gen-lang-client-0302375476/cloud-run-source-deploy
```

目前 YAML 使用 `:latest`。正式環境建議改用 commit SHA 作為不可變 tag，
避免 revision 無法準確追溯來源。

## 7. 部署 LiteLLM

LiteLLM container 監聽 port `4000`：

```bash
gcloud run deploy ntpu-litellm \
  --image=asia-east1-docker.pkg.dev/gen-lang-client-0302375476/ntpu-ai/litellm:latest \
  --region=asia-east1 \
  --port=4000 \
  --no-allow-unauthenticated \
  --set-secrets=LITELLM_MASTER_KEY=LITELLM_MASTER_KEY:latest,GEMINI_API_KEY=GEMINI_API_KEY:latest,ANTHROPIC_API_KEY=ANTHROPIC_API_KEY:latest,OPENROUTER_API_KEY=OPENROUTER_API_KEY:latest,NVIDIA_NIM_API_KEY=NVIDIA_NIM_API_KEY:latest
```

取得 LiteLLM URL：

```bash
gcloud run services describe ntpu-litellm \
  --region=asia-east1 \
  --format='value(status.url)'
```

注意：目前 Router 呼叫 LiteLLM 使用 `LITELLM_MASTER_KEY` HTTP Bearer token，
但如果 LiteLLM Cloud Run 設為 `--no-allow-unauthenticated`，Router 還必須取得
Cloud Run IAM ID token。現有程式沒有附加該 ID token，因此有兩種選擇：

1. 讓 LiteLLM endpoint 可被呼叫，再由 LiteLLM master key 保護。
2. 修改 Router，加入 Cloud Run service-to-service ID token。

正式環境推薦第 2 種。採用現有程式、不修改程式時，需將上方參數改成
`--allow-unauthenticated`，並確認 LiteLLM master key 足夠強且沒有外洩。

## 8. 部署 Router Backend

先將 `LITELLM_URL` 換成上一節取得的 URL：

```bash
gcloud run deploy ntpu-router \
  --image=asia-east1-docker.pkg.dev/gen-lang-client-0302375476/cloud-run-source-deploy/ntpu-router:latest \
  --region=asia-east1 \
  --port=8000 \
  --allow-unauthenticated \
  --service-account=ntpu-router@gen-lang-client-0302375476.iam.gserviceaccount.com \
  --set-env-vars=LITELLM_BASE_URL=LITELLM_URL,JUDGE_MODEL_ALIAS=judge-model,MEMORY_MODEL_ALIAS=memory-model,SMALL_MODEL_ALIASES=cloud-small-claude\\,cloud-small-gemini,MEDIUM_MODEL_ALIASES=cloud-medium-claude\\,cloud-medium-gemini,LARGE_MODEL_ALIASES=cloud-large-claude\\,cloud-large-gemini,GCS_BUCKET=ntpu-ai-uploads,CHAT_RATE_LIMIT_PER_MINUTE=20,GUEST_CHAT_RATE_LIMIT_PER_MINUTE=5,UPLOAD_RATE_LIMIT_PER_MINUTE=10 \
  --set-secrets=LITELLM_MASTER_KEY=LITELLM_MASTER_KEY:latest,FIREBASE_SERVICE_ACCOUNT_B64=FIREBASE_SERVICE_ACCOUNT_B64:latest,TAVILY_API_KEY=TAVILY_API_KEY:latest,OPENAI_API_KEY=OPENAI_API_KEY:latest
```

Router 必須允許瀏覽器匿名連到首頁與登入頁；實際 API 授權由 Firebase ID
token 處理，因此 Cloud Run 本身使用 `--allow-unauthenticated`。

如未使用 Tavily 或 OpenAI Whisper，可從 `--set-secrets` 移除對應項目。

## 9. Router 環境變數

### 核心

| 變數 | 說明 |
|---|---|
| `LITELLM_BASE_URL` | LiteLLM endpoint |
| `LITELLM_MASTER_KEY` | Router 呼叫 LiteLLM 的 Bearer key |
| `FIREBASE_SERVICE_ACCOUNT_B64` | Base64 Firebase 服務帳戶 JSON |
| `GCS_BUCKET` | 附件 bucket，預設 `ntpu-ai-uploads` |
| `ALLOWED_ORIGINS` | CORS 白名單；正式環境不要保留 `*` |

### 模型路由

| 變數 | 說明 |
|---|---|
| `JUDGE_MODEL_ALIAS` | 難度判斷模型 |
| `MEMORY_MODEL_ALIAS` | 長期記憶壓縮模型 |
| `SMALL_MODEL_ALIASES` | small 候選模型，逗號分隔 |
| `MEDIUM_MODEL_ALIASES` | medium 候選模型，逗號分隔 |
| `LARGE_MODEL_ALIASES` | large 候選模型，逗號分隔 |
| `TINY_MODEL_ALIAS` | 選填 tiny 模型 |
| `AUTO_EXCLUDED_MODELS` | 自動路由停用模型 |
| `NO_TOOL_MODELS` | 不支援 tool calling 的模型 |

### 地端模型

| 變數 | 說明 |
|---|---|
| `LOCAL_LLM_BASE_URL` | 地端 OpenAI-compatible endpoint |
| `LOCAL_LLM_API_KEY` | 地端 endpoint key |
| `LOCAL_MODEL_NAME_MAP` | alias 與 provider model ID 對照 |
| `LOCAL_SMALL_MODEL_ALIASES` | 地端 small aliases |
| `LOCAL_MEDIUM_MODEL_ALIASES` | 地端 medium aliases |
| `LOCAL_LARGE_MODEL_ALIASES` | 地端 large aliases |
| `CF_ACCESS_CLIENT_ID` | Cloudflare Access service token ID |
| `CF_ACCESS_CLIENT_SECRET` | Cloudflare Access service token secret |

地端模型的完整 Tunnel 設定請見 `docs/cloudflare-tunnel-setup.md`。

### 功能與限制

| 變數 | 預設 | 說明 |
|---|---:|---|
| `CHAT_RATE_LIMIT_PER_MINUTE` | `20` | 每位使用者每分鐘聊天請求 |
| `GUEST_CHAT_RATE_LIMIT_PER_MINUTE` | `5` | 每個訪客識別與來源每分鐘聊天請求 |
| `UPLOAD_RATE_LIMIT_PER_MINUTE` | `10` | 每位使用者每分鐘上傳／轉錄請求 |
| `MEMORY_MAX_CHARS` | `2000` | 長期記憶最大字數 |
| `MEMORY_COMPRESS_INTERVAL_HOURS` | `3` | 長期記憶壓縮間隔 |
| `TAVILY_API_KEY` | 空 | 網路搜尋 |
| `OPENAI_API_KEY` | 空 | Whisper 語音轉文字 |

## 10. 自訂網域與 Firebase 回跳

設定 Cloud Run domain mapping 或放在 HTTPS Load Balancer 後方後：

1. 將正式網域加入 Firebase Authorized domains。
2. Firebase Email Link template 的 action URL 改用正式網域。
3. Router 設定 `ALLOWED_ORIGINS=https://正式網域`。
4. 設定 Firebase Authentication email custom domain。
5. 在 DNS 補齊 Firebase 提供的 TXT／CNAME，以及寄件網域需要的
   SPF、DKIM、DMARC。

前端會以 `location.origin + location.pathname` 作為 Email Link 回跳網址，
因此正式入口網域必須與 Firebase Authorized domains 一致。

## 11. 驗證部署

取得 Router URL：

```bash
ROUTER_URL=$(gcloud run services describe ntpu-router \
  --region=asia-east1 \
  --format='value(status.url)')
```

健康檢查：

```bash
curl "$ROUTER_URL/health"
```

預期結果：

```json
{"status":"ok"}
```

部署後至少逐項測試：

- 首頁可載入，瀏覽器 Console 沒有 CSP、CORS 或 Firebase 錯誤。
- Email Link 可以寄出並回到相同正式網域。
- 符合資格的學校信箱可以登入。
- 不符合資格的新帳號會被 `/me` 拒絕。
- 對話可串流回應。
- 重新整理後可從 Firestore 恢復對話。
- 附件可上傳、預覽並送入模型。
- 管理員面板可讀寫路由設定。
- Cloud Run log 沒有 Firebase credential、GCS 或 LiteLLM 401/403。

查看 log：

```bash
gcloud run services logs read ntpu-router \
  --region=asia-east1 \
  --limit=100

gcloud run services logs read ntpu-litellm \
  --region=asia-east1 \
  --limit=100
```

## 12. 更新與回滾

更新流程：

```bash
git switch main
git pull --ff-only origin main
gcloud builds submit --config=cloudbuild.litellm.yaml .
gcloud builds submit --config=cloudbuild.router.yaml .
```

重新部署後檢查 revisions：

```bash
gcloud run revisions list \
  --service=ntpu-router \
  --region=asia-east1
```

回滾流量：

```bash
gcloud run services update-traffic ntpu-router \
  --region=asia-east1 \
  --to-revisions=REVISION_NAME=100
```

## 13. 部署前核對

由於倉庫無法代表 GCP Console 的完整現況，每次部署前需核對：

- [ ] GCP project 與 region 是否仍為文件中的值。
- [ ] 線上 Cloud Run service 名稱是否為 `ntpu-router`、`ntpu-litellm`。
- [ ] Cloud Run 使用的服務帳戶與 IAM 是否正確。
- [ ] 所有 Secret Manager secret 存在，且服務帳戶可讀。
- [ ] Firebase project 與前端 Firebase Web 設定相同。
- [ ] Firebase Email Link、Authorized domains 與信件模板已設定。
- [ ] Firestore database 與 GCS bucket 已建立。
- [ ] Router 的 `LITELLM_BASE_URL` 指向正確 LiteLLM revision。
- [ ] `ALLOWED_ORIGINS` 已限制為正式網域。
- [ ] Cloud Run CPU、memory、timeout、concurrency、min/max instances 已確認。
- [ ] 已設定 Budget alerts、Cloud Monitoring 與錯誤告警。
- [ ] 多 instance 前已處理目前單機記憶體 rate limiter 的一致性問題。

## 14. 目前已知的部署風險

1. `cloudbuild.*.yaml` 將 project、region、repository 與 `latest` tag 寫死，
   不利於 dev／staging／production 分離與精準回滾。
2. `FIREBASE_SERVICE_ACCOUNT_B64` 使用長效 JSON key；應優先改為 Cloud Run
   Application Default Credentials。
3. LiteLLM 的 Cloud Run IAM 驗證尚未整合到 Router，目前主要依賴
   LiteLLM master key。
4. Router 只有一個 Uvicorn process；高併發前需壓力測試並設定 Cloud Run
   concurrency、CPU、memory 及 max instances。
5. Rate limiter 儲存在單一 instance 記憶體，多 instance 時限制不一致，
   應改用 Redis／Memorystore 或其他集中式儲存。
6. Firebase 設定目前直接寫在前端 HTML；雖然 Firebase Web config 本身不是
   私密金鑰，仍應依環境分離設定，避免部署到錯誤 project。
7. Email Link 寄件網域、模板與垃圾信問題需要在 Firebase Console 和 DNS
   處理，無法只靠部署 repository 解決。
