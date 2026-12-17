# 脊椎健康存摺：Google 登入版設定步驟

這個資料夾有三個檔案：
- `index.html`：網頁本體，已經接好 Google 登入和雲端存摺
- `firestore.rules`：資料庫安全規則，讓每個人只能看到自己的紀錄
- `README.md`：就是這份說明

全部用免費方案就夠了，大約 20 分鐘可以完成。

## 一、建立 Firebase 專案
1. 用 Google 帳號登入 https://console.firebase.google.com ，按「建立專案」，名稱隨便取（例如 spine-passbook）。Google Analytics 可以關掉。
2. 進到專案後，按左上角齒輪 →「專案設定」→ 往下找到「你的應用程式」，按 `</>`（網頁）圖示新增一個網頁應用程式。
3. 畫面會出現一段 `firebaseConfig = { ... }`。把裡面的 `apiKey`、`authDomain`、`projectId`、`appId` 四個值複製起來。

## 二、開啟 Google 登入
1. 左側選單「建構」→「Authentication」→「開始使用」。
2. 「登入方式」分頁 → 選「Google」→ 啟用 → 填支援電子郵件 → 儲存。

## 三、開啟資料庫並貼上規則
1. 左側選單「建構」→「Firestore Database」→「建立資料庫」，位置選 `asia-east1`（台灣），模式選「正式版模式」。
2. 建好後切到「規則」分頁，把 `firestore.rules` 的內容整段貼上，按「發布」。

## 四、把設定貼進網頁
用記事本或 VS Code 打開 `index.html`，找到最下面這段：

```js
const firebaseConfig = {
  apiKey: "",
  authDomain: "",
  projectId: "",
  appId: ""
};
```
把第一步複製的四個值填進引號裡，存檔。
（`apiKey` 放在網頁裡是正常的，它不是密碼；真正保護資料的是第三步的規則。）

## 五、把網頁放上網路
Google 登入只能在 `https://` 網址上用，直接雙擊打開本機檔案不能登入。擇一即可：

**方法 A：GitHub Pages（最簡單）**
1. 在 GitHub 建一個 **公開（Public）** 的 repository，上傳 `index.html`。
2. repository 的 Settings → Pages → Source 選 `main` 分支 → Save。
3. 約一分鐘後會得到網址，例如 `https://你的帳號.github.io/spine-passbook/`。

**方法 B：Firebase Hosting**
需要在電腦安裝 Node.js，執行 `npm install -g firebase-tools`、`firebase login`、`firebase init hosting`，把 `index.html` 放進 `public` 資料夾後執行 `firebase deploy`。

## 六、允許你的網址登入
回到 Firebase →「Authentication」→「設定」分頁 →「授權網域」→ 新增你的網址網域（例如 `你的帳號.github.io`）。沒加的話，按登入會出現 `auth/unauthorized-domain` 錯誤。

## 檢查是否成功
1. 打開網址 → 按右上「用 Google 登入」→ 選帳號。
2. 到「設定」→ 產生 7 天虛擬資料。
3. 用手機打開同一個網址、登入同一個帳號，「我的存摺」應該會出現一樣的資料。

## 小提醒
- 沒登入時網頁照樣能用，紀錄只會存在那台裝置。第一次登入時，裝置上原有的紀錄會自動搬到雲端。
- 換電腦改檔案後，要重新上傳 `index.html` 才會更新。
