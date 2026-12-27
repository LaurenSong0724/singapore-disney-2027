Once Upon Our Time — V4｜GitHub Pages 更新版（2026-12-27）

【更新方式】先備份目前 GitHub repository。將 ZIP 解壓縮後，將內部 index.html、sw.js、manifest.json、icon.svg、art 與 fonts 資料夾及 README.txt 上傳至原本 GitHub Pages 發布的根目錄（不要把整個 ZIP 上傳，也不要再包一層資料夾）。若原本有其他自訂檔案，保留它們。Commit changes，等 Pages 部署完成，再重新整理手機及電腦的網站。

【本版】延續 V3 原創夢幻童話美術、六大篇章、逐層景點索引、原有資料 ID 與 Supabase 專案設定。V4 新增每日陸上時間軸（1/14僅登船前，1/18僅下船後；無船上預排），船上攻略獨立；導覽使用 Navigator App。時間、完成狀態、排序變更使用原有 trip_sync 的 itinerary 分類。保險為考慮中，尚未投保。沒有新增旅行預算統計、相簿及紀念日記。

【字型】fonts 內為原始上傳的 SIL OFL 1.1 字型與授權檔，請一併上傳，不必自行安裝字型。離線閱讀首次需完整連線載入並成功快取；離線修改目前未開放。

【注意】GitHub Pages 的 HTML/JS 是可公開讀取的。請不要將護照、訂單代碼、房號、私人通行碼、Supabase service_role key 或其他私人資料寫入程式。現有 publishable key 不是管理密鑰，但 Supabase 的 RPC/RLS 需確保未驗證使用者無法讀寫；本版保留原有設定，未使用真實通行碼做遠端同步測試。已選景點清單與時間軸為旅遊計畫，不代表正式票券或官方場次；部分細項尚無實景圖及詳細核實資訊。頁面使用原創示意插畫。即時匯率仍為手動換算。

【舊版快取】若已安裝舊 PWA，開啟網站後重新整理等待 V4 service worker 生效，再關閉及開啟。不要直接清除網站儲存空間，以免遺失本機驗證狀態。
