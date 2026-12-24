# Cozy Fluffy 雲感輕眠被

一頁式的商品介紹網站。訪客在這裡認識商品，再前往 Mixx 商品頁購買。

本專案使用 HTML 與 CSS 製作，只有主圖輪播與花色放大使用 JavaScript。不需要安裝套件，也沒有後端。

## 開啟網站

1. 用 VS Code 開啟這個資料夾。
2. 安裝 VS Code 擴充功能「Live Server」。
3. 在 `index.html` 上按右鍵，選擇「Open with Live Server」。

存檔後，瀏覽器會自動更新。

## 檔案說明

| 位置 | 內容 |
| ---- | ---- |
| `index.html` | 頁面的所有內容與結構 |
| `css/base.css` | 顏色、間距等共用設定 |
| `css/sections.css` | 各區塊的樣式 |
| `css/faq.css` | 範例區塊「常見問題」的樣式 |
| `js/main.js` | 主圖輪播與花色放大 |
| `images/` | 圖片 |
| `docs/` | 規格、開發計畫、實作規範與範例說明 |
| `AGENTS.md` | AI Agent 要遵守的規則 |

## 從哪裡開始

1. 讀 [Tutorial.md](Tutorial.md)，了解每次開發的步驟。
2. 讀 [範例說明](docs/guides/example-faq.md)，看懂「常見問題」怎麼做出來。
3. 打開[開發計畫](docs/spec/development-plan.md)，從 FE-01 開始。

## 部署

平常在 `main` 分支開發。推送到 `deploy` 分支時，會自動發佈到 GitHub Pages。第一次上線的設定步驟見開發計畫的 FE-08。
