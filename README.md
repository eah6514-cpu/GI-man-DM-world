# 基層慢性病整合照護
## GitHub Pages 部署
1. 解壓縮 ZIP，進入 clinical-guide 資料夾（若解壓後已直接看見 index.html，使用該層即可）。
2. 將 index.html、diabetes 資料夾、assets 資料夾及 README.md 上傳到 GitHub repo 根目錄（保留資料夾結構）。可一併上傳 .nojekyll。
3. Repo Settings → Pages → Build and deployment → Deploy from a branch → main → /(root) → Save。
4. 待部署成功後，Settings → Pages 顯示網站網址。一般專案網址為 https://帳號.github.io/儲存庫名稱/ 。
5. 若已用其他 branch 或 /docs 部署，請對應調整。所有內部連結採相對路徑，支援專案子目錄和離線本機瀏覽。
## 檔案架構
- index.html：首頁
- diabetes/quick/index.html：精華版（速查先展開，其他按需展開）
- diabetes/full/index.html：完整版本（保留所有 11 章）
- diabetes/medications/index.html：用藥策略
- diabetes/nhi/index.html：健保與糖心腎
- diabetes/practice/index.html：門診實務
- assets/style.css：全站樣式
- assets/app.js：搜尋、展開收合、錨點定位
- assets/search-index.js：搜尋索引
## 擴充
新增疾病時，可複製 diabetes 目錄並修改各頁標題、相對導覽、章節 id。首頁新增主題卡片；搜尋索引新增該疾病章節的 title、text、url（相對於網站根目錄）。同一疾病完整版與主題頁內容需同步更新。
## 內容說明
沿用 2026/12/30 原 HTML 的醫療文字及來源，未重新查核指引與給付規定。請在臨床使用前核對有效規定。原文包含個人 Notion 連結；如公開網站，請先檢查是否適合公開該連結。網站不含病人資料欄位、不需要伺服器或登入。
