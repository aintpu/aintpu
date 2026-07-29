# NTPU AI 新 GCP：必須手動操作清單

目標專案：

- 顯示名稱：`aintpuai`
- GCP／Firebase Project ID：`aintpuai-fa4fc`
- 管理帳號：`aintpu@gmail.com`
- GitHub：`https://github.com/aintpu/aintpu`

本文件只列出必須由專案擁有者親自確認、付款、操作 DNS，或登入第三方帳號
才能完成的事項。Cloud Run、Artifact Registry、IAM、Secret Manager、建置、
部署和健康檢查等技術操作由 Codex 接續執行。

## 現在必須先完成

### 1. 連結 GCP 計費帳戶

這是目前部署的硬性阻擋。尚未連結 Billing 時，Google 不允許啟用 Cloud Run、
Cloud Build、Artifact Registry、Secret Manager，也不允許建立新的 Storage
bucket。

操作：

1. 開啟：
   `https://console.cloud.google.com/billing/linkedaccount?project=aintpuai-fa4fc`
2. 選擇「連結帳單帳戶」。
3. 選擇你要付款的 Billing Account。
4. 確認專案顯示「已啟用計費」。

若尚無 Billing Account，需要先新增付款方式。Firebase Blaze 沒有固定月租，
但會依超出免費額度的實際用量計費。

完成後回覆：

> Billing 已連結

### 2. 啟用 Firebase Email Link 登入

登入方式需要在 Firebase Console 親自確認：

1. 開啟：
   `https://console.firebase.google.com/project/aintpuai-fa4fc/authentication/providers`
2. 若畫面要求，先點「開始使用」。
3. 選擇「電子郵件／密碼」。
4. 開啟「電子郵件／密碼」。
5. 同時開啟「電子郵件連結（無密碼登入）」。
6. 儲存。

不要開啟讓所有人都能繞過後端網域限制的其他登入方式，除非已先討論。

目前程式允許的新帳號網域：

- `@gm.ntpu.edu.tw`
- `@ms.ntpu.edu.tw`
- `@mail.ntpu.edu.tw`

完成後回覆：

> Email Link 已啟用

## 上線前必須完成

### 3. 修改 Firebase 登入信件模板

1. 開啟：
   `https://console.firebase.google.com/project/aintpuai-fa4fc/authentication/emails`
2. 找到 Email Link／無密碼登入信件。
3. 設定寄件者名稱，例如：
   `NTPU AI`
4. 建議標題：
   `【NTPU AI】您的登入連結`
5. 建議內容：

   ```text
   您正在登入 NTPU AI。

   請點擊下方按鈕完成登入。此連結僅供本次登入使用，
   請勿轉寄給其他人。

   若您沒有提出登入要求，請直接忽略本信。
   ```

6. 按鈕文字建議：
   `登入 NTPU AI`
7. 確認語言為繁體中文。

信件模板只能改善內容，不能單獨保證郵件不進垃圾信。

### 4. 設定自訂寄件網域與 DNS

若要改善垃圾信問題，需要一個你能管理 DNS 的自有網域。`@gmail.com` 地址
不能作為自訂寄件網域。

可用範例：

- `auth.ntpuai.com`
- `login.ntpuai.com`
- 經校方授權的 NTPU 子網域

Firebase 操作：

1. Authentication → Templates。
2. 編輯登入信件。
3. 選擇「自訂網域」。
4. 輸入要使用的網域。
5. Firebase 會顯示需要加入的 DNS 紀錄。

DNS 管理平台操作：

1. 加入 Firebase 提供的 TXT／CNAME。
2. 設定或確認 SPF。
3. 設定 DKIM。
4. 設定 DMARC。
5. 等待 DNS 生效後回 Firebase 按驗證。

如果使用 `ntpuai.com`，需要登入目前管理該網域的 DNS／Cloudflare 帳號。
Codex 可以提供紀錄值與核對結果，但登入、付款、網域所有權驗證仍需由你確認。

### 5. 設定預算警示

Budget alert 不會自動停止服務，但可以避免未注意到異常費用。

1. 開啟：
   `https://console.cloud.google.com/billing/budgets?project=aintpuai-fa4fc`
2. 建立預算。
3. 建議先設低額測試預算，例如每月 US$10～20。
4. 建議警示門檻：50%、80%、100%。
5. 確認通知 Email 正確。

實際預算金額屬於付款決策，必須由你決定。

### 6. 輪替已暴露的金鑰

帳號轉移手冊包含完整明碼金鑰，而且目前檔案位於 OneDrive 同步目錄。正式
上線前應視為已暴露並輪替。

需要登入各供應商後重新產生：

- Gemini API key
- OpenRouter API key
- OpenAI API key

還需要重新產生一組足夠強的 `LITELLM_MASTER_KEY`，不要繼續使用短的測試值。

Claude 模型統一透過 OpenRouter 呼叫，因此不需要 `ANTHROPIC_API_KEY`。目前也先
不啟用 NVIDIA NIM、Tavily、地端模型與 Cloudflare Access。

完成後不要把新金鑰貼進文件、Git 或聊天室。可在本機以安全方式準備，或直接
在 GCP Secret Manager Console 建立；Secret 名稱如下：

- `LITELLM_MASTER_KEY`
- `GEMINI_API_KEY`
- `OPENROUTER_API_KEY`
- `OPENAI_API_KEY`

Codex 可以在 Billing 啟用後建立 Secret 容器；密鑰值仍應由你在本機或 Console
輸入，避免再次散布。

## 依需求決定

### 7. 舊資料處理（已決定）

新專案全新開始，不搬移下列舊資料：

- Firebase Authentication 使用者
- Firestore 對話、長期記憶、路由設定與管理員資料
- 舊 GCS 使用者附件

舊專案不會因本次部署而刪除；需要時仍可另外封存或清除。

### 8. 正式自訂網站網域（已決定：`ntpu.ai`）

正式網址使用 `https://ntpu.ai`，並讓 `https://www.ntpu.ai` 也可開啟網站。

本專案的前端與 API 由同一個 Cloud Run Router 服務提供，聊天使用 SSE 串流。
Firebase Hosting 對 Cloud Run 動態內容有 60 秒逾時限制，不適合可能超過 60 秒
的模型回覆。Cloud Run 直接 Domain Mapping 仍是 Preview，Google 也不建議用於
正式服務。因此採用官方推薦的 Global External Application Load Balancer。

Cloud Run Router 部署成功後，手動操作如下。

#### 8.1 驗證網域所有權

1. 使用管理 `ntpu.ai` 的 Google 帳號開啟
   [Google Search Console](https://search.google.com/search-console/welcome)。
2. 選擇「網域」，輸入 `ntpu.ai`。
3. 將畫面提供的 TXT 記錄加入目前的 DNS 管理平台。
4. 回到 Search Console 按「驗證」。

這個 TXT 記錄只用來證明所有權，不會影響目前網站或郵件。

#### 8.2 建立正式 Load Balancer

1. 開啟
   [GCP Load Balancing](https://console.cloud.google.com/net-services/loadbalancing/list/loadBalancers?project=aintpuai-fa4fc)。
2. 按「建立負載平衡器」。
3. 選擇 Application Load Balancer、Public facing、Global external。
4. 名稱填 `ntpu-web-lb`。
5. 建立 Serverless NEG：
   - 名稱：`ntpu-router-neg`
   - 區域：`asia-east1`
   - 類型：Cloud Run
   - 服務：`ntpu-router`
6. 將 NEG 加入新的 Backend service，名稱填 `ntpu-router-backend`。
7. Frontend 建立 HTTPS `443`：
   - 保留新的 Global static IP，名稱填 `ntpu-web-ip`
   - 建立 Google-managed certificate，名稱填 `ntpu-ai-cert`
   - 憑證網域填 `ntpu.ai` 與 `www.ntpu.ai`
8. 另建立 HTTP `80` frontend，設定自動重新導向 HTTPS。
9. 檢查後按「建立」。

Load Balancer 會產生一個固定的 IPv4 位址。先記下來，下一步要放進 DNS。

#### 8.3 設定 DNS

在目前管理 `ntpu.ai` 的 DNS 平台加入：

| 類型 | 名稱 | 值 |
|---|---|---|
| `A` | `@` | Load Balancer 的固定 IPv4 |
| `A` | `www` | 同一個固定 IPv4 |

若 DNS 使用 Cloudflare，憑證核發期間先設成 **DNS only／灰色雲朵**，不要開
Proxy。確認 Google-managed certificate 狀態為 `ACTIVE`、網站可正常開啟後，
再決定是否啟用 Cloudflare Proxy。

DNS 通常數分鐘生效，但 SSL 憑證可能需要最多 24 小時。

#### 8.4 Firebase Authentication

1. 開啟
   [Firebase Authentication Settings](https://console.firebase.google.com/project/aintpuai-fa4fc/authentication/settings)。
2. 在 Authorized domains 加入：
   - `ntpu.ai`
   - `www.ntpu.ai`
3. 不要輸入 `https://`，也不要加路徑。

目前前端 Email Link 的回跳網址使用 `location.origin` 動態產生，因此從
`ntpu.ai` 寄出的登入信會自動回到 `https://ntpu.ai`，不需要寫死網址。

#### 8.5 上線後收緊存取

確認首頁、訪客聊天與 Email Link 登入都正常後：

1. 將 Router 的 `ALLOWED_ORIGINS` 設為
   `https://ntpu.ai,https://www.ntpu.ai`。
2. 將 Router Cloud Run ingress 改成
   `internal-and-cloud-load-balancing`，避免使用者繞過 Load Balancer 直接存取
   `run.app` 網址。
3. 測試 `ntpu.ai`、`www.ntpu.ai`、HTTPS 重新導向與長時間串流回覆。

網站網域與 Firebase 驗證信寄件網域是兩項不同設定。網站上線後，可再到
Authentication → Templates 為驗證信設定 `ntpu.ai` 的自訂寄件／動作連結網域；
該步驟會另外提供 TXT、CNAME、SPF 與 DKIM 記錄。

### 9. 校方郵件允許清單

即使 SPF、DKIM、DMARC 正確，學校郵件系統仍可能依自己的政策攔截外部驗證信。
若持續進垃圾信，需由校方資訊單位將以下項目加入允許清單：

- 實際寄件地址
- 自訂寄件網域
- Firebase／Identity Platform 寄件來源

這需要校方郵件管理員操作，程式無法強制信件進入收件匣。

## 已由 Codex 完成

- [x] `main` 已推送到 `https://github.com/aintpu/aintpu`
- [x] Google Cloud CLI 已安裝
- [x] 已登入 `aintpu@gmail.com`
- [x] 已選定 GCP project `aintpuai-fa4fc`
- [x] Firebase Web App 已建立
- [x] 程式已換成新 Firebase Web config
- [x] Firestore `(default)` 已建立於 `asia-east1`
- [x] Router runtime service account 已建立
- [x] Router Firestore、Firebase Auth、Storage IAM 已配置
- [x] Cloud Build 映像路徑已切換到新 project
- [x] 正式環境已改用 Application Default Credentials，不建立 Firebase JSON 私鑰
- [x] 已決定不搬移舊 Authentication、Firestore 與 GCS 資料
- [x] 已決定正式網站網域為 `ntpu.ai`
- [x] 已清理約 13.87 GB 本機空間

## Billing 啟用後由 Codex繼續

- [ ] 啟用 Cloud Run、Cloud Build、Artifact Registry、Secret Manager API
- [ ] 建立 Artifact Registry repository
- [ ] 建立 `aintpuai-uploads` bucket
- [ ] 建立並綁定 Secret Manager secrets
- [ ] 建置 LiteLLM container
- [ ] 部署 LiteLLM Cloud Run
- [ ] 建置 Router container
- [ ] 部署 Router Cloud Run
- [ ] 設定 Cloud Run IAM、資源限制與環境變數
- [ ] 建立 Global External Application Load Balancer
- [ ] 等待使用者加入 `ntpu.ai` DNS 記錄並完成 SSL
- [ ] 將 `ntpu.ai` 與 `www.ntpu.ai` 加入 Firebase Authorized Domains
- [ ] 執行健康檢查與訪客聊天測試
- [ ] 測試 Email Link 登入與三個 NTPU 網域
- [ ] 提交並推送新 GCP 設定

## 最短回覆格式

完成必要人工步驟後，可直接回覆：

```text
Billing 已連結
Email Link 已啟用
全新開始（或：搬全部舊資料）
先使用 run.app（或提供正式網域）
```
