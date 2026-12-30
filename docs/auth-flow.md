# Google OAuth 登入流程與架構說明

這份文件依照目前專案程式說明 Google OAuth 登入、Passport session 與本地登入的實際運作方式。

## 1. 完整登入時序

### 1. 使用者進入 Google 登入入口

1. **瀏覽器**：使用者點擊或直接訪問 `/auth/google`。
2. **Server**：`routes/auth-routes.js` 的 `/auth/google` 路由執行 `passport.authenticate("google", ...)`。
3. **Server**：Passport 產生 Google OAuth 授權請求，要求 `profile` 與 `email` 權限，並使用 `prompt: "select_account"` 讓使用者選擇帳號。
4. **瀏覽器**：收到導向 response，前往 Google 登入／授權頁面。

### 2. Google 驗證使用者並回傳授權結果

5. **Google**：使用者登入 Google 帳號並確認是否授權此應用程式取得 profile 與 email。
6. **Google**：產生一次性授權碼 `code`，將瀏覽器導回 `/auth/google/redirect`。
7. **瀏覽器**：對自己的 Server 發出 `/auth/google/redirect?code=...`。

### 3. Server 向 Google 換取資料

8. **Server**：redirect 路由上的 `passport.authenticate("google")` 開始處理 callback。
9. **Server**：Passport 使用收到的 `code`，以及設定中的 Client ID、Client Secret 向 Google 換取 access token。
10. **Google**：驗證授權碼及 callback 設定，回傳 access token 與對應的使用者資料。
11. **Server**：Google Strategy 的 verify callback 收到 `accessToken`、`refreshToken` 與 `profile`。
12. **Server**：使用 `profile.id` 查找 MongoDB；找到就沿用本地使用者，找不到就建立新使用者，保存名稱、Google ID、頭像與 email。
13. **Server**：查找或建立完成後呼叫 `done(null, foundUser)` 或 `done(null, savedUser)`，把本地使用者交回 Passport。

### 4. Passport 建立登入 Session

14. **Server**：Passport 呼叫 `serializeUser`，目前只把 MongoDB 使用者的 `_id` 放進 session。
15. **Server**：`express-session` 建立或更新 Session，把 session 資料寫入 Session store，並產生簽名後的 session cookie。
16. **瀏覽器**：接收並保存 session cookie；之後請求可能自動帶上這個 cookie。
17. **Server**：Google redirect callback 完成後導向 `/profile`。

### 5. 後續請求還原登入使用者

18. **瀏覽器**：前往 `/profile`並自動帶上 session cookie。
19. **Server**：`express-session` 根據 cookie 找到對應 Session；`passport.session()` 啟動 session 還原流程。
20. **Server**：Passport 呼叫 `deserializeUser`，使用 Session 裡的 `_id` 查找 MongoDB。
21. **Server**：找到使用者後呼叫 `done(null, foundUser)`，Passport 將使用者放到 `req.user`。
22. **Server**：`authCheck` 檢查 `req.isAuthenticated()`，通過後執行下一個 callback。
23. **Server**：Profile route 使用 `req.user._id` 查詢該使用者的文章。
24. **Server**：把 `req.user` 與文章資料傳給 EJS，瀏覽器收到個人頁面。

後續請求不需要再向 Google 驗證一次，主要依靠：

```text
session cookie -> session -> MongoDB 使用者 ID -> req.user
```

## 2. Middleware 與 Callback 職責拆解

### Express 與 Session Middleware

#### `express.json()`

解析 JSON request body，讓後續可以透過 `req.body`取得資料。

#### `express.urlencoded({ extended: true })`

解析 HTML 表單送出的 URL encoded body。本地註冊與登入表單會經過這個 middleware。

#### `express-session`

負責建立或取得 Session、從 cookie 找到 Session，以及提供 `req.session`。

目前設定：

```js
{
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: { secure: false }
}
```

- `resave: false`：Session 沒變更時，不強制重存。
- `saveUninitialized: false`：尚未初始化的 Session 不一定會存入 store。
- `secure: false`：目前允許本機 HTTP cookie。
- `secret`：簽名 session cookie 的金鑰。

正式環境應搭配 HTTPS、持久化 session store，以及更完整的 cookie 設定。

#### `passport.initialize()`

初始化 Passport，讓 Passport 可以處理目前 request 的認證資訊。它需要在 `passport.session()`之前執行。

#### `passport.session()`

從目前 request 的 Session 還原登入使用者，並與 `deserializeUser`配合，把 Session 裡的使用者 ID 還原成完整使用者物件。

#### `connect-flash`

提供一次性訊息，例如註冊成功、帳號密碼錯誤或密碼太短。

#### 自訂 Flash Middleware

```js
app.use((req, res, next) => {
  res.locals.success_msg = req.flash("success_msg");
  res.locals.error_msg = req.flash("error_msg");
  res.locals.error = req.flash("error");
  next();
});
```

它把 flash 訊息放到 `res.locals`，讓 EJS 模板可以直接使用。

### Passport Callback

#### `serializeUser`

登入成功後執行：

```js
passport.serializeUser((user, done) => {
  done(null, user._id);
});
```

責任是決定哪些使用者資訊要保存進 Session。目前只保存 MongoDB `_id`，不保存完整使用者物件或 Google access token。

#### `deserializeUser`

每次需要還原登入狀態時執行：

```js
passport.deserializeUser(async (_id, done) => {
  let foundUser = await User.findOne({ _id }).exec();
  done(null, foundUser);
});
```

它收 Session 裡的 `_id`，查找 MongoDB 使用者，並把完整使用者物件交給 Passport；Passport 最後把使用者放到 `req.user`。

#### Google verify callback

Passport 收到 Google profile 後呼叫：

```js
async (accessToken, refreshToken, profile, done) => {
  // 查找或建立使用者
}
```

- `accessToken`：目前對 Google API 授權的 access token，本專案沒有保存或使用。
- `refreshToken`：可用來更新 access token，本專案沒有保存；並非所有 OAuth 流程都一定取得。
- `profile`：Google 回傳的使用者資料。
- `done`：把驗證結果交回 Passport。

目前流程為：用 `profile.id`查找本地使用者，找到就沿用，找不到就建立；最後呼叫 `done(null, user)`。

#### Local verify callback

本地登入透過 `LocalStrategy`查找使用者並比對密碼：

1. 使用表單 email 查找 MongoDB 使用者。
2. 使用 bcrypt 比對表單密碼與資料庫中的密碼雜湊。
3. 成功呼叫 `done(null, foundUser)`。
4. 失敗呼叫 `done(null, false)`。

### Route Callback

Route callback 是 Express 負責處理 HTTP request 的函式，例如：

```js
(req, res) => {
  return res.redirect("/profile");
}
```

它不是 Passport 的 verify callback。

- `/auth/google`：啟動 OAuth，將瀏覽器導向 Google。
- `/auth/google/redirect`：接收 Google callback，驗證後導向 `/profile`。
- `/auth/login`：表單送出後由 Local Strategy 驗證，成功導向 `/profile`，失敗導回登入頁。
- `/auth/signup`：驗證密碼、檢查 email 重複、bcrypt 雜湊密碼並建立使用者。
- `/auth/logout`：呼叫 `req.logOut`、清除登入狀態並導回首頁。

### `authCheck`

`routes/profile-routes.js` 的 `authCheck`檢查 `req.isAuthenticated()`；已登入就呼叫 `next()`，否則限制使用者進入受保護頁面。

目前未登入分支使用：

```js
res.render("/auth/login")
```

通常應改成：

```js
res.redirect("/auth/login")
```

否則可能把 route 路徑誤當成不存在的 view 路徑。

## 3. 課程簡化處與實務踩雷

### OAuth state 與 CSRF 防護

目前沒有明確設定 `state: true`。實務上應確認流程確實產生隨機 state、保存於 Session、callback 回來時驗證且一次性使用。state 可降低 Login CSRF風險，避免攻擊者誘導受害者把自己的瀏覽器關聯到不屬於自己的第三方帳號。

### 一般表單 CSRF

註冊、登入與文章 POST 路由目前沒有看到 CSRF token middleware。正式服務對修改資料或登入狀態的請求應考慮 CSRF token、Origin／Referer 驗證及合理的 SameSite cookie；不能只用 CORS 解決 CSRF。

### Token 儲存與使用

Google verify callback 收到 `accessToken`與 `refreshToken`，但目前沒有保存。這套專案只用 Google 驗證身份，不呼叫其他 Google API，因此暫時不保存可能也沒問題。

如果未來需要使用 Google Drive、Gmail 或 Calendar，就需要考慮加密保存、權限最小化、撤權機制、refresh token 是否必要以及 Logout 時是否撤銷第三方 Token。不要假設 `refreshToken`一定存在。

### 敏感欄位外洩

使用者模型包含 `password`、`googleID`、`email`等欄位。如果未來直接回傳整個 User JSON，可能洩漏密碼雜湊或其他不必要資料。

建議：

- 密碼欄位設定 `select: false`。
- 建立公開資料與內部資料的分離。
- 不回傳 password hash。
- 不回傳不必要的 Google ID。
- 不把 refresh token 放進一般使用者物件。

目前 profile view 顯示 Google ID；它不是密碼，但通常不應無條件讓一般使用者看到。

### Google profile 欄位可能缺少

目前直接使用：

```js
profile.photos[0].value
profile.emails[0].value
```

資料缺少時可能拋錯。實務上應先檢查欄位，必要時提供 fallback 或拒絕登入。

### Callback 錯誤處理

Google verify callback 沒有明顯的 `try/catch`與 `done(error)`。資料庫查找或保存失敗時，應交給 `done(error)`，記錄 Server log，並向使用者顯示一般化錯誤。

### 帳號綁定策略

目前只用 `googleID`查找使用者。如果未來要按 email 綁定已存在帳號，就需要確認 Google email 是否已驗證、是否要求使用者確認及是否允許合併，否則可能產生帳號接管風險。

### Session Store 與 Cookie

目前使用預設 MemoryStore，Server 重啟後 Session 可能消失，也不適合多個 Server process 共享。正式環境應使用 Redis、MongoDB session store 或其他持久化 store。

Cookie 也應考慮 `httpOnly`、`secure`、`sameSite`、合理過期時間與登出時完整清除。

### 使用者資料驗證與正規化

本地註冊目前只檢查密碼長度與 email 是否重複。正式環境應考慮 email 格式與大小寫正規化、密碼強度、註冊／登入頻率限制及避免帳號列舉。

### Profile 頁的 XSS 風險

Profile 頁使用：

```ejs
<%- posts[i].content %>
```

這表示文章內容不經 HTML 轉義就直接輸出。若來自使用者輸入，可能造成 Stored XSS。除非確實需要允許可信任 HTML，否則應使用：

```ejs
<%= posts[i].content %>
```

### authCheck 的未登入導向

目前未登入分支使用：

```js
res.render("/auth/login")
```

通常應改為：

```js
res.redirect("/auth/login")
```

### Session fixation

正式登入成功後，建議重新產生或旋轉 Session ID，避免攻擊者預先設置的 Session 被沿用。

## 4. 核心概念三句總結

OAuth 的核心是讓 Google 先驗證使用者，Server 再依 Google 回傳的身份資訊查找或建立自己的本地使用者。  
Passport 負責串起第三方登入、serialize／deserialize 與 `req.user`，Express Session 則負責讓瀏覽器後續請求維持登入狀態。  
整套登入的關鍵資料流是：`Google 驗證身份 -> Server 建立或查找本地使用者 -> Session 保存使用者 ID -> req.user 還原登入使用者`。
