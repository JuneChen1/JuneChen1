# Hi, I'm June!

歡迎來到我的 GitHub 空間！我是一位熱衷於技術分享、正在持續精進程式能力的開發者。

👉 專案展示主頁：[https://junenaga.com](https://junenaga.com/)

---

## 🚀 專案開發 | Projects
### 🛠️ 個人專案

* **圖個方便 | PicShare** - 圖片分享網站 

  [專案連結](https://github.com/JuneChen1/image-sharing-platform)

  <details>
  <summary>💡 核心功能 </summary>
  
  * **素材探索**：串接 Unsplash API 即時搜尋高畫質攝影照片，支援未登入探索與關鍵字檢索。
  * **社群分享**：貼上 Unsplash 網址並自訂標籤（最多 10 個）即可發布，首頁支援分類篩選與最新／熱門排序。
  * **收藏管理**：支援新增、改名與刪除個人收藏庫（每人上限 10 個），同一張照片可重複歸類至多個清單。
  * **合規導流**：不代管或代理下載圖檔，點擊下載一律導向原頁面並完整標示攝影師致謝（Attribution）。
  * **權限後台**：具備完整會員驗證機制，管理員可透過後台停權帳號、強制刪圖、匯出 CSV 並監控 API 額度。
  * **安全架構**：實作後端代理層保護 API 金鑰，並以 Docker 容器化部署於 AWS（EC2 + RDS）搭配 Cloudflare Tunnel 零入站埠防護。
  </details>

* **圖片工具箱 | Image Tools** — 提供圖片尺寸調整、格式轉換與拼接等功能。

  [專案連結](https://github.com/JuneChen1/image-tools)
  <details>
  <summary>💡 核心功能 </summary>
  
  * **圖片分割**：將單張圖片切分為 2~10 張直條圖，並可單張下載或打包 ZIP。
  * **圖片合併**：可將 2~3 張圖片由上至下拼接為長圖，並支援調整順序與自訂分隔線顏色。
  * **批次壓縮**：壓縮時可自由調校品質 (10%–100%) 與最長邊限制，並顯示省下的容量百分比。
  * **批次轉檔**：將圖片批次轉換為 WebP、JPEG、PNG 或 AVIF 格式，轉為 JPEG 時提供自訂背景填色以處理透明圖層。
  </details>

* **影片工具箱 | Video Toolbox** — 提供瀏覽器端影片轉 GIF、剪輯影片與擷取畫面等功能。

  [專案連結](https://github.com/JuneChen1/video-tools)
  <details>
  <summary>💡 核心功能 </summary>

  * **影片轉 GIF**：指定起點與長度（3 / 5 / 10 秒），支援調整幀率（5–15 fps）與寬度（320–640 px），並透過兩階段調色盤提升畫質。
  * **剪輯影片**：以 0.1 秒精度設定起終點，提供不重編碼、保留原畫質與容器的「快速模式」；以及重新編碼為 H.264 + AAC MP4 的「精準模式」。
  * **擷取畫面**：免載入 ffmpeg，直接透過瀏覽器播放與 canvas 即時擷取原始解析度畫面（最多 20 張），支援 PNG 無損或 JPEG 格式。
  * **本地隱私處理**：基於 WebAssembly 在瀏覽器內完成所有運算，單檔上限 650 MB，支援 MP4、MOV、MKV、WebM 等多種格式。
  </details>
  

* **Discord 提醒助手** — 在 Discord 建立單次或週期提醒，也支援用 CSV 批次匯入。

  [專案連結](https://github.com/JuneChen1/discord-bot)
  <details>
  <summary>💡 核心功能 </summary>
  
  * **智慧排程**：自訂事件與提醒時間（預設事件前一天台灣時間 22:00 通知）。
  * **記憶設定**：可透過 `/remind-default` 儲存個人專屬的預設通知時間。
  * **清單管理**：支援分頁顯示、日期區間查詢（`/reminders-range`）與線上編輯/刪除。
  * **批次匯入**：支援上傳 CSV 檔案一次建立多筆提醒，並具備自動去重機制。
  * **持久防斷**：自動讀取 JSON 資料，Bot 重啟後會自動重新排程並清除過期資料。
  </details>

---
## 🚀 團隊協作專案 | Projects
* **圖片壓縮與轉檔** — 為圖片檔案進行尺寸調整、格式轉換的工具。
  
  [專案連結](https://github.com/JuneChen1/imageCompress)
   <details>
  <summary>💡 核心功能 </summary>
  
  * **高效圖片壓縮**：提供圖片體積縮減功能，可大幅降低檔案大小。
  * **多格式支援**：支援常見圖片格式（如 JPEG、PNG、WebP 等）的輸入與處理。
  * **靈活參數設定**：允許使用者調整壓縮品質（Quality），以滿足不同的輸出需求。
  * **批次處理能力**：支援一次對多張圖片進行壓縮，提升處理大量圖片時的效率。
  </details>
---

## ✍️ 技術寫作 | Blog
我喜歡將學習到的知識內化並分享出來，歡迎看看我的技術文章：
* [Medium](https://medium.com/@juneee)
* [HackMD](https://hackmd.io/community/@junenaga)

---

## 🥷 程式修練 | Codewars
也會透過刷題來鍛鍊邏輯思考與演算法能力：

[![Codewars Profile Badges](https://www.codewars.com/users/JuneChen1/badges/small)](https://www.codewars.com/users/JuneChen1)
