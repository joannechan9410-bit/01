# 聯大文創系｜榮耀典藏

國立聯合大學文化創意與數位行銷學系得獎作品展示網站。純 HTML、CSS 與 JavaScript，無需建置步驟或後端服務。

## 本機預覽

直接開啟 `index.html`，或使用任何靜態檔案伺服器。

## 部署到 Render

此專案附有 `render.yaml`，可將 GitHub 儲存庫連結至 Render Blueprint 建立 Static Site。若已在 Render 建立 Docker 類型的 Web Service，專案也提供 `Dockerfile` 與 `nginx.conf`，建置後會由 Nginx 在 Render 預設的 10000 埠提供網站。

## 更新作品

編輯 `app.js` 最上方的 `works` 陣列。每件作品提供標題、作者、年度、類別、獎項、作品簡介與展示色彩。類別篩選按鈕位於 `index.html`。`palettes` 物件內的 SVG 為示意插畫，可用取得授權的作品圖片替換。

## 資料說明

目前內容是網站視覺與互動展示用的示意得獎紀錄，不代表聯大文創系實際歷屆獲獎名單。對外發布前請換成系所核實資料，並確認作者姓名、作品圖片及簡介的公開授權。
