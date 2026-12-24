# 暮らし帳｜Kurashi Note

日式手帳風格的個人收支與存款目標 PWA。使用原生 HTML、CSS、JavaScript，無框架、無付費素材、無付費 API、無後端資料庫。

## 功能

- 收入／支出新增、修改、刪除
- 自訂收入／支出類別：新增、重新命名、刪除（同步更新既有紀錄）
- 語音記帳：辨識繁體中文語音，預填項目、金額、類型與推測類別，確認後才可儲存
- 日期、項目、類別、金額與備註
- 每月收入、支出、結餘與歷史累計淨存款
- 存款目標、達成率與進度條
- 近 6 個月收支長條圖、當月收入／支出分類圓餅圖、結餘趨勢圖
- 關鍵字、收支類型、類別、日期區間篩選
- CSV 匯入／匯出、JSON 完整備份／還原
- RWD 響應式介面與 PWA 離線快取

## 語音記帳說明

語音輸入使用瀏覽器內建 Web Speech API（繁體中文 `zh-TW`），不需付費 API。需使用支援語音辨識的瀏覽器並允許麥克風，建議使用最新版 Chrome／Edge。語音辨識結果僅會填入表單草稿，不會自動建立帳務；請檢查項目、金額及分類後自行按下儲存。不同瀏覽器與裝置的語音支援程度可能不同。

## 本機執行

直接開啟 `index.html` 可使用主要記帳功能。PWA 安裝及 Service Worker 離線快取需透過 HTTPS 或 localhost 提供網站。

## GitHub Pages 部署

本專案附 GitHub Actions 工作流程：`.github/workflows/deploy.yml`。

1. 將專案檔案推送至 repository 的 `main` 分支。
2. 在 GitHub repository 開啟 **Settings → Pages**，將 **Build and deployment → Source** 設為 **GitHub Actions**。
3. 到 **Actions** 確認 `Deploy Kurashi Note to GitHub Pages` 工作流程成功。
4. 網站網址為 `https://<GitHub帳號>.github.io/<repository名稱>/`。
5. 手機使用 Safari／Chrome 開啟網站，選擇「加入主畫面」即可安裝。

之後每次推送至 `main`，GitHub Actions 都會自動重新部署。

## Git 版本管理

建議使用語意化版本標籤，例如 `v1.0.0`、`v1.1.0`。每次功能更新先提交 commit，再推送到 `main`；重要版本建立 Git tag／GitHub Release。版本更新請同步維護 `CHANGELOG.md`。

## 資料與隱私

- 帳本使用瀏覽器 `localStorage`，不會自動上傳至 GitHub 或任何伺服器。
- 各瀏覽器／裝置資料互相獨立，不提供雲端同步。
- 清除瀏覽器資料、重設裝置或更換瀏覽器前，請先匯出 JSON 備份。
- JSON 匯入會取代目前資料；CSV 匯入會新增紀錄。
- GitHub Pages 公開的是網站程式碼，不是使用者的本機記帳資料。

## 計算方式

- 每月結餘 = 當月收入 − 當月支出。
- 累計存款 = 全部歷史收入 − 全部歷史支出。
- 達成率 = max(0, 累計存款) ÷ 目標金額；進度條最多顯示 100%。
- 此數字是帳面淨結餘推估，不代表銀行帳戶實際餘額。

## 專案結構

```text
kurashi-note/
├── .github/workflows/deploy.yml
├── .gitignore
├── .nojekyll
├── CHANGELOG.md
├── README.md
├── icon.svg
├── index.html
├── manifest.webmanifest
└── sw.js
```
