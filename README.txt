Once Upon Our Time — V5.19｜圖文旅遊手冊（2027-01-02）

更新 GitHub Pages
1. 先備份原 repository，保留原有其他自訂設定。
2. 將本 ZIP 解壓縮，把所有內部檔案與資料夾（index.html、sw.js、manifest.json、icon.svg、fonts/、photos/、photo-credits.html、README.txt）放到原本 GitHub Pages 發布根目錄，覆蓋同名檔案。不要把 ZIP 本身或外層新資料夾當網站根目錄。
3. Commit changes，等待 Pages 完成部署，以原本網址重新整理網站。若已安裝 PWA，關閉後重新開啟一次；不要清除網站資料，避免失去裝置驗證狀態。
4. 既有 Supabase 專案、Publishable Key、RPC、同步資料表和權限不需要重新設定。本版不修改資料庫 schema，也不改舊景點 ID、時間軸 ID 或既有同步分類。

V5 變更：首頁及景點大圖、25 張實景／美食照片、九天日期選單、上下日切換、可操作的行程卡片及 Google Maps、手機版佈局。刪除重複提醒與技術性說明。1/15–1/17 只有日期及船上攻略入口，不預排任何船上活動；1/14、1/18 的原陸上時間軸維持不變。所有 V4.2 時間軸原始資料仍在。旅行筆記使用原本 itinerary 分類的獨立 travelNote 標記，不需要新增資料表。

景點完成狀態、時間調整、排序、個人及共同清單、記帳、手動匯率、預約、同步授權及自訂字型功能保留；需要同步的修改在已授權且連線的裝置使用。首次載入完成快取後可離線瀏覽已快取頁面，離線修改仍未開放。未授權時可正常閱讀行程。

照片：本包包含 25 張來自網路的景點／餐點參考照片，並附來源於 photo-credits.html 與 photos/credits.json，部分為搜尋預覽解析度。著作權歸原權利人，來源連結不代表已取得公開重製授權。若要公開分享或長期公開發布，請先確認各照片授權或換成自己拍攝、具公開授權的相片。照片並非票券或實際班次保證。原字型授權檔均保留，紀念章和票根原插畫未變。

驗證：原 V4.2 共492個資料項目均保留，新增3個不含活動時間軸的海上日期。本機 JavaScript 模擬既有 Supabase 讀寫及頁面渲染，檢查日期切換、完成標記、排序、改時間、清單、護照與搜尋；25張 JPG 可解碼，快取清單中的資源都存在。未對正式 Supabase 增刪改資料，未在真實手機或實際部署後進行驗證；請更新後以既有裝置試一次同步。Threads 貼文可讀取，影片因登入限制未能完整播放；改版使用釜山 V124 原始碼及貼文文字作參考。

V5.11：新增工具頁新加坡 GST / eTRS 退稅資訊，移除電子旅行護照、紀念票券及其 art/ 圖檔。舊 GitHub 專案的 art/ 資料夾已不再使用，可自行刪除。舊 Supabase 蓋章紀錄不刪除，其他同步資料維持原狀。

V5.13：1/14–1/17 新增 42 個共用船上探索項目（七大主題區、表演、角色、遊樂設施、餐飲及購物），保留 Navigator、天氣和 SG Arrival Card，不預排日期或時間。完成後未完成清單自動隱藏該項，可展開已完成清單復原。船上探索清單可離線勾選，待有網路且原 Supabase 裝置已授權時自動同步；其他功能仍維持原同步規則。既有景點 ID、同步分類及資料庫設定不變。1/18 LUGGME 改為 T3 一樓 Arrival Hall，Coach Door 旁 McDonald’s 對面會面點；23:00 為目標取件時間，需在預約時指定並確認，非已預約。
資料參考：使用者提供的 LUGGME 官網及船上主題、購物、活動截圖；Disney Cruise Line 主題區 https://disneycruise.disney.go.com/en-ca/ships/adventure/themed-areas/ 、表演 https://www.disney.sg/article-live-shows-to-discover-on-disney-adventure 、甲板資訊 https://wdwnt.com/2026/03/ship-layout-deck-plans-for-the-disney-adventure/ 、LUGGME https://luggme.biz/services-luggme-transfer.html 。活動時間及實際會面位置依 Navigator 或預約確認。
驗證：本機 JS 測試沿用 V5.12 全套回歸，新增離線完成、後續日期隱藏、復原、重新同步、T3 取件與 SGAC 測試；未對正式 Supabase 讀寫。實際手機測試未進行。

V5.14：1/11去程 CI755 和1/19回程 CI756 獨立攻略，保留舊有 flight ID（舊回程瀏覽紀錄會轉至 flight-return）。1/11新增15:00 URiDE 出發、台中國際機場與東海2站擇一取車、桃園 T1 還車導航；14:30為較保險的建議出發時間，並非實際交通預測。URiDE APP 核對站點/車格；未確認實際庫存或預約。1/12機場抵達攻略不顯示導航，Grab 與飯店導航放入獨立飯店攻略。固定航班、抵達、出發及預約活動不顯示完成按鈕，彈性行程保留完成及排序，移除內建行程改時間功能。攻略含內部導航時不顯示重複外層導航，Google Maps 直接開啟路線。恢復辰宇落雁體，保留原封面英文字。已完成本機回歸測試；未在實際手機或正式 GitHub Pages 上測試，未修改正式 Supabase。
URiDE 站點參考：https://www.uridego.com.tw/detail/TaichungAirport 、https://www.uridego.com.tw/detail/TPENEWOPEN 、https://tcparking.taichung.gov.tw/ParkWeb/FileHandler.ashx?fileid=20520 （東海2站停車場登記；URiDE實際指定車位依 App）。

V5.15：依確認，1/11 從家出發時間由15:00改為14:30，其餘行程及功能不變。

V5.16：使用者確認台中機場 URiDE Google Maps 連結，維持 1/11 14:30 出門。辰宇落雁體只套用於 CJK、字形放大，英文/數字/SQL 改回易讀字體；攻略頂部不再顯示官方網站與整頁標記完成，日程外卡不顯示完成，保留內層清單勾選與排序。Google Maps 先開啟目的地（而非從台灣直接計算行車路線），HarbourFront 纜車站使用實際 Place ID。T3 Grab 詳列 L1 領行李、Arrival Pick-up 下 B1、Door 1–5、App 選門及等車。纜車兩線按序分組，刪除重覆子卡。USS 由85縮至39個項目，保留原有遊樂設施、商店及餐飲、地球先拍與使用者提供的可用表演、New York Minions 見面會；未提供場次的舊表演亦不排入主線。其餘角色見面和拍照景點隱藏，舊 ID 保留供相容；新 USS 排序 key 與舊版分開，未授權/離線時可直接上下排序，連線授權後同步。場次來自使用者提供 App，建議順序非實際預約；Express 排隊時間不保證，16:00 Bumble Beats 若延誤，18:00 與 Let It Snow 二擇一。無重複每卡園區地圖。官方參考：https://www.changiairport.com/en/at-changi/facilities-and-services-directory/designated-pick-up-points.html 、https://mountfaberleisure.com/attraction/singapore-cable-car/ 、https://www.rwsentosa.com/en/play/universal-studios-singapore/park-map 。
驗證：本機 JS 全套回歸通過，新增離線排序與同步、舊版回程/隱藏攻略還原、T3 Grab、纜車站精確連結及使用者場次測試。未在實機或正式 GitHub Pages 部署測試，也未修改正式 Supabase。

V5.17：恢復 V5.15 原本英文與數字使用的字型、字級及封面 Start 按鈕樣式；單獨以 CJK unicode-range 將辰宇落雁體中文字形放大 140%，保留原非中文 fallback。V5.16 所有行程、功能、同步 key 不變。未在真實裝置確認字型顯示效果。

V5.18：手機 720px 以下辰宇落雁體 CJK 字形由 140% 放大至 190%，桌機及英文數字原字型與字級維持 V5.17。已付款四筆門票（兩人合計 NT$15,282）整理到票券及預約管理，僅作靜態摘要，不自動新增 Supabase 記帳或預約資料；若部署公開 GitHub Pages，摘要價格仍可在 HTML 原始碼看到。待預約：1/18 LUGGME。未於實體手機驗證字型。

V5.19：重整為原創童話書封面、單欄圖文卡片，手機左右滑動完成或跳過、拖曳把手排序、下方可復原；本機操作不依賴雲端，授權連線後同步既有 JSON 記錄。更新 URiDE 及亞坤精確連結、取車時間、纜車分段、樹洞捷徑、迪士尼展、登船隨身袋及退稅快捷入口。新增 59 張搜尋預覽圖，無法確認精確照片時明示區域參考圖，保留來源。原始圖文 https://lemonteaandchocolate.com/asia-zh/fort-canning-tree-tunnel-guide/ 、纜車 https://mountfaberleisure.com/attraction/singapore-cable-car/ 、迪士尼當期展 https://www.gardensbythebay.com.sg/gardenofwonder 。

驗證：V5.19 本機模擬測試涵蓋未授權及離線的排序、左右滑狀態、復原、工具記帳／清單、已購票券、取車導航、樹洞、登船隨身袋、退稅與重新授權後同步。尚未在實際手機觸控或正式 Supabase/GitHub Pages 上測試。
