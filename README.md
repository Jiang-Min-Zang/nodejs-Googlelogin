# Google OAuth 會員登入練習

這是一個使用 Node.js、Express、Passport、MongoDB 與 Google OAuth 2.0 的會員登入練習專案，包含 Google 登入、本地註冊／登入、Session 登入狀態與個人頁面。完整登入流程請看：[docs/auth-flow.md](docs/auth-flow.md)

## 環境需求

- Node.js
- npm
- MongoDB，預設連線位址為 `mongodb://localhost:27017/exampleDB`
- Google Cloud Console 專案及 OAuth 2.0 用戶端
- 可在本機使用的瀏覽器

## 安裝與啟動

```bash
npm install
node index.js
```

Server 預設監聽：

```text
http://localhost:8080
```

啟動前請確認 MongoDB 已經運行，並在專案根目錄建立 `.env`。

## .env 設定

專案實際使用到的變數只有：

```env
GOOGLE_CLIENT_ID=你的_Google_Client_ID
GOOGLE_CLIENT_SECERT=你的_Google_Client_Secret
SESSION_SECRET=請填入足夠長且隨機的字串
```

注意：程式使用的是 `GOOGLE_CLIENT_SECERT`，其中 `SECERT` 的拼法沒有多寫 `R`，設定時必須與程式一致。

`.env` 不應提交到 Git。至少應將以下內容加入 `.gitignore`：

```gitignore
.env
node_modules/
```

## Google Cloud Console 設定重點

1. 建立或選取 Google Cloud 專案。
2. 設定 OAuth consent screen。
3. 建立 OAuth 2.0 Client ID，Application type 選擇 `Web application`。
4. 在 Authorized JavaScript origins 加入：

```text
http://localhost:8080
```

5. 在 Authorized redirect URIs 加入：

```text
http://localhost:8080/auth/google/redirect
```

這個 URI 必須與程式使用的 callback 完全一致，包括協定、主機、Port、路徑以及結尾斜線。

本機開發時，Google 對於測試使用者、OAuth consent screen 狀態與程式碼中的 callback 設定都可能影響登入結果。

## 目錄結構

```text
.
├── index.js                 # Express 啟動、Middleware、Session、路由掛載
├── package.json             # npm 套件與專案設定
├── config/
│   └── passport.js          # Passport serialize、deserialize 與登入策略
├── models/
│   ├── user-model.js        # 使用者資料模型
│   └── post-model.js        # 文章資料模型
├── routes/
│   ├── auth-routes.js       # 註冊、登入、登出、Google OAuth 路由
│   └── profile-routes.js    # 個人頁與文章頁、登入驗證 Middleware
├── views/
│   ├── *.ejs                # 頁面模板
│   └── partials/            # 共用模板
└── docs/
    └── auth-flow.md         # 完整驗證與登入流程說明
```

## 主要檔案職責

- `index.js`
  - 連接 MongoDB
  - 設定 EJS
  - 設定 Express body parser
  - 設定 `express-session`
  - 初始化 Passport
  - 掛載 flash 訊息
  - 掛載認證與個人頁路由
  - 在 Port 8080 啟動 Server

- `config/passport.js`
  - 設定 Google OAuth Strategy
  - 設定 Local 登入 Strategy
  - 定義 `serializeUser`
  - 定義 `deserializeUser`
  - 查找或建立 Google 使用者

- `routes/auth-routes.js`
  - 顯示註冊、登入頁
  - 處理本地註冊及登入
  - 啟動 Google OAuth
  - 接收 Google OAuth callback
  - 處理登出

- `routes/profile-routes.js`
  - 驗證使用者是否登入
  - 顯示個人資料
  - 處理文章新增與查詢

- `models/user-model.js`
  - 定義本地使用者與 Google 使用者的資料欄位
  - 保存名稱、Google ID、頭像、email、密碼雜湊等資料

- `models/post-model.js`
  - 定義文章與作者關聯

## 常見錯誤排查

### `redirect_uri_mismatch`

表示 Google 收到的 callback URI，與 Google Cloud Console 註冊的不一致。

請檢查：

1. Server 是否確實運行在 `http://localhost:8080`
2. Google Console Authorized redirect URIs 是否包含：

```text
http://localhost:8080/auth/google/redirect
```

3. 程式中的 Google Strategy 是否有使用正確的 callback 路徑
4. 是否因為環境使用 `127.0.0.1` 而不是 `localhost`
5. 是否使用了錯誤的 Port
6. 是否有結尾斜線差異

目前程式在 Google Strategy 中設定的是：

```js
callbackURL: "/auth/google/redirect"
```

正式環境建議明確設定完整的 callback URL，不要依賴主機或 Port 推測。

### CORS 錯誤

這套流程的主要導向是：

```text
瀏覽器 -> /auth/google -> Google -> /auth/google/redirect -> Server
```

一般不是由前端直接呼叫 Google API，因此通常不需要為這個流程安裝 CORS middleware。

若瀏覽器顯示 CORS 錯誤，應先確認：

1. 是否在瀏覽器直接對 Google OAuth endpoint 使用 Ajax/fetch
2. 是否誤把 OAuth callback 當一般前端 API 呼叫
3. 是否使用錯誤的 callback 或前端網址
4. 是否實際是第三方 API 的 CORS 限制，而不是 OAuth redirect 問題

OAuth 授權頁與 callback 通常依靠瀏覽器導向，不應依照一般 API 的方式補一個 CORS 設定來解決。

### Session 沒存到或重新整理後變成未登入

請依序確認：

1. `express-session` 是否放在 `passport.initialize()` 之前：

```js
app.use(session(...));
app.use(passport.initialize());
app.use(passport.session());
```

目前程式已符合此順序。

2. `SESSION_SECRET` 是否存在且不是空值。
3. 瀏覽器是否允許 cookie。
4. 是否使用了不同的 Port、主機或瀏覽器 profile。
5. 開發者工具是否看到 session cookie。
6. 是否因為 Server 重啟而遺失 Session；目前使用預設 MemoryStore，重新啟動 Server 後 Session 可能消失。
7. 目前設定為 `cookie: { secure: false }`，適合本機 HTTP 測試；正式 HTTPS 環境應使用 HTTPS cookie 設定。

正式環境應使用可持久化的 Session store，例如資料庫或 Redis store，而不是預設 MemoryStore。
