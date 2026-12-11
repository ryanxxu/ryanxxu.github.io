# Ryan's Space（ryanxxu.github.io）

使用者用**繁體中文**溝通。純靜態網站（HTML/CSS/JS），無後端、無 build，部署在 GitHub Pages。

## 架構（使用者決定維持三層）
```
index.html                         第 1 層：入口頁 "Ryan's Space"（以使用者自己維護的版本為準，勿整份覆蓋）
travel/index.html + trips.js       第 2 層：旅行清單（依開始年份分組，狀態標籤：進行中／即將出發／已結束）
travel/hokkaido-2026/              第 3 層：行程頁（2026-11-19 ~ 11-23，札幌、小樽、美瑛富良野（D3 Klook 巴士團）、D4 札幌市區、D5 回程）
  index.html  css/style.css  js/app.js
  edit.html        網站內編輯器（使用者自己改資料、直接發布）
  js/data.js       明文行程 window.TRIP —— .gitignore 排除，絕不上傳
  js/data.enc.js   加密資料 window.TRIP_ENC —— 上傳這個
tools/encrypt.mjs                  node tools/encrypt.mjs <密碼≥8字> [folder]
tools/decrypt.mjs                  node tools/decrypt.mjs <密碼> [folder]（從 data.enc.js 還原 data.js）
```

## 更新行程的流程（新 session 沒有 data.js）
0. **使用者會直接用網站編輯器發布**，所以 repo 裡的 data.enc.js 才是最新版，本機 data.js 隨時可能過期：動手前一律先 `git pull origin main`，再從 data.enc.js 解密。
1. 向使用者要密碼（密碼絕不寫進 repo）→ `node tools/decrypt.mjs <密碼>` 還原 data.js。
2. 依使用者描述修改 data.js（欄位見 README）。
3. `node tools/encrypt.mjs <同一組密碼>` → 確認 `git status` 沒有 data.js → commit + push main。
4. 密碼不變，所以 `#k=` 免密碼分享連結繼續有效。
5. push 後用 `gh run list -R ryanxxu/ryanxxu.github.io -L 2` 確認「pages build and deployment」有對應這次 push 的新執行且 success；沒有就推一個空 commit 重新觸發。

**網站內編輯器 `edit.html`**（主要編輯方式）：行程頁解鎖後，設定過 GitHub 權杖的裝置右上會出現「✎ 編輯」（`canEdit()` 看 localStorage `trip:edit:gh`；沒設定的人看不到）。編輯頁用 GitHub Contents API 讀 `travel/hokkaido-2026/js/data.enc.js`（main），在瀏覽器用行程密碼解密；按「發布」→ 重新加密 → PUT 回 main（帶 sha，409 時提示再按一次），約 1～2 分鐘 Pages 更新。發布前會再讀一次雲端：雲端在編輯期間被改過時，編輯器沒有的欄位與 `routeMap` 一律用雲端版。權杖是使用者自建的 Fine-grained token（只限 ryanxxu.github.io、Contents 讀寫），只存在使用者瀏覽器，絕不寫進 repo。分頁：每日行程（含「⇅ 拖拉排序」模式）、航班、待確認、住宿、同行・備註、Wishlist（表單＋拖拉，空白列發布時清掉）、區域（名稱、對應 Wishlist、經緯度）、基本；已沒有 JSON 欄位。Claude 改完 data.js 推上 main 後，使用者下次開編輯器就會讀到，不需要另外同步。
編輯入口有兩個：右上「✎ 編輯」（有權杖才顯示）＋頁尾一律顯示的「✎ 編輯行程」連結（iPhone 主畫面 App 與 Safari 的 localStorage 是分開的，主畫面 App 第一次要從頁尾進去設定權杖）。
行程頁不再用 `<script src="js/data.enc.js">`：`loadEnc()` 用 `fetch(cache:'no-cache')` 每次向伺服器確認（避開 Pages 的 max-age=600 快取），離線時退回 `force-cache`；回到頁面（visibilitychange）若伺服器版本不同就自動重新載入。
舊的 Claude 編輯器 Artifact https://claude.ai/artifact/BAZaEjdYMgdaeyr9jgW19R （db `trip/current`）已停用，不要再從那裡套用資料（會蓋掉網站編輯器的修改）。
- 入口頁北海道卡片連到 `travel/`（第二層），不直接進行程頁。
- 新增旅程：放資料夾 + `travel/trips.js` 加一筆 + 入口頁 `TRAVEL` 陣列加一筆（兩處要同步）。
- 舊的 `ryanxxu/hokkaido` repo 已不用（請使用者自行刪除；本環境無法刪 repo）。

## 行程頁（app.js）— 一頁式
- 英文選單 HOME｜FLIGHT｜DAYS｜STAY｜NOTES（A 膠囊式：淺藍灰膠囊，目前段落深藍底白字；手機寬度 ≤640px 固定在畫面最下面、圖示＋文字（使用者選 B，`NAVICO` 線條圖示），寬螢幕在上方），點了捲到該段，捲動時自動標示（scrollspy）。右上只留「匯率」「分帳」；天氣自動抓、30 分鐘快取，回到頁面時過期就重抓（沒有更新按鈕）。
- HOME：標題、時鐘、倒數、ROUTE MAP 按鈕（不放縮圖；`TRIP.routeMap`：靜態 SVG＋圖例，**存在加密資料裡**，不可放成公開圖片檔；點開放大、可左右滑動；目前 3 張：Overview／Sapporo City（D1、D2 早晚、D5）／Day 4 Sapporo，由 session scratchpad 的 build3.js 產生（新 session 需從 data.js 的 svg 手動改）；只畫大景點間的大概移動時間，行程變動不會自動更新，要手動重畫；更新行程時記得把 routeMap 一起放回 data.js 並同步編輯器。編輯器存檔前會先讀雲端最新版，保留它沒有的欄位，且 routeMap 一律用雲端版（舊頁面不會蓋掉新圖）；套用編輯器資料時仍要檢查 routeMap.updated 是否為最新）、待確認；旅程期間多一張「進行中／接下來」卡片（今天行程結束後顯示「明天」第一項），點了跳到時間軸那一列並閃一下（`nextHtml()`、`jumpTo()`）。FLIGHT：`TRIP.flights[]`（dir、date、airline、no、from、to、dep、arr、pnr、cost、note）登機證卡片，並自動排進當天時間軸，時間軸上用短標題「CI130　桃園 → 新千歲」（不要再在 days.items 放航班）。
- DAYS：D1–D5 切換（只顯示日期與星期，不放天氣；旅程期間預設當天，否則 Day 1）；當天標題區＝大日期數字與標題底部對齊、上方一行「NOV 週四 Day 1/5」；下面一個天氣方塊（地區、天氣圖示、低/高溫、降雨/降雪、資料來源｜右側日出/日落/天黑）；再來 NOTE 框 = 當天待確認＋`reminders`（「名稱：說明」名稱加粗）＋`notes`（備案）＋該地區 Wishlist（`pool`，每次開啟頁面都收起、不記住展開狀態）；下面是直式時間軸，**不顯示類別**（使用者覺得花俏）：一般深藍圓點、交通空心點＋灰斜體（`cat:"move"`）、航班 ✈、候選紅圈、日落金點、旅程中的紅色 NOW 線。行程/飯店/航班的 `note` 可含換行，網站分行顯示（pre-wrap）。
- STAY：飯店卡片（`inn <= date < out`）。住宿也自動排進每日時間軸（🛏 圖示）：退房日最上面「出門前　退房 ○○」（可用 hotel.`outTime` 指定時間；備註裡的 Check-out 時間顯示成「11:00 前退房」），每晚最後一列「今晚　住宿 ○○」＋地圖圖釘；名稱去掉括號英文。取行李／換飯店由使用者在行程手動加。
- NOTES：一張備註卡片、一行一則（`TRIP.memo[]`，「名稱：說明」名稱加粗），沒有子分類、沒有勾選框。舊的 `prep`／`shops` 已轉進 memo（`memoOf()` 仍可讀舊資料）；CAUTIONS 已併入各天 `reminders`；WISHLIST 在每天 NOTE 裡。
- 舊網址相容：`#/day/<n>` 切到該天並捲到 DAYS、`#/prep` 捲到 NOTES、`#/area/<id>` 切到該區第一天。
- 字級：內文 17px（iPhone 16 Pro），最小 13px；可點元素外觀不變但觸控範圍放大到約 44pt；使用者偏好段落／選單用英文。
- 「今天」以目的地時區 `Asia/Tokyo` 判斷。localStorage key 前綴 `trip:<pathname>:`。已移除頁內編輯功能。
- 改版前先做在草稿分支並截圖（iPhone 16 Pro 402×874），使用者確認後再併入 main。

## 作品：床墊試躺評價（mattress/）
- 入口頁 PROJ 第一格（原「作品 4」）→ `mattress/`。單檔 `mattress/index.html`；原版是 Claude Artifact https://claude.ai/artifact/3qzzztfJ9eg8JRhmaXHPNL （用 Claude db 同步，和網站版資料不互通）。
- 雲端同步：資料加密（同行程的 AES-GCM＋PBKDF2 250000）存成 `mattress/data.enc.js`（`window.MAT_ENC`），由頁面用 GitHub Contents API 讀寫；檔案由使用者第一次按「☁ 儲存」時在頁面上建立，Claude 不經手密碼。
- 看紀錄只要密碼（localStorage `mattress:pass`，或分享連結 `#k=<密碼>`，載入後自動從網址移除）；儲存要 GitHub 權杖，沿用行程的 `trip:edit:gh`。讀取無權杖時走未驗證 API，被限流就退回讀 Pages 上的 data.enc.js。
- 未儲存的修改先存在 localStorage `mattress-trial-v1`（含 `base`＝上次雲端版本）。儲存前先讀雲端，以「款式／品牌」為單位三方合併（自己改過的用自己的，其餘用雲端），409 自動重試一次；回到頁面超過 30 秒自動重新讀取。

## 隱私
GitHub Pages 一定公開 → 行程資料用 AES-256-GCM + PBKDF2(250000) 加密，瀏覽器 WebCrypto 解密，可選擇記住密碼。明文一旦 commit 進 git 歷史就無法收回。

## 設計
- 行程頁：HOME「山稜 SVG」、登機證／住宿卡「票券風」虛線、DAYS 標題區「極簡雜誌風 + 淡雪點」（`decoSnow()`）。配色 snow #f7f9fb、navy #17304f、ice #6fa8d6、berry #b84a62（候選/待確認）。地區色一律用同色系藍灰 `TONES`（依地區順序，不用資料裡的 color）。字體：大標題（手冊名、每日標題、大日期、住宿日期）用 Google Fonts **Noto Serif TC**（`.serif`），其餘含時間軸行程名稱一律黑體。卡片統一白底＋1px 線＋圓角 12、無陰影（只有登機證保留陰影與深色頭）。密碼畫面同風格（山稜、PRIVATE TRIP、全寬解鎖鈕、分享連結提示）。大標題粗體；所有地圖連結（時間軸、飯店、營業時間、Wishlist）都是名稱後面的線條地圖圖釘（SVG `PIN`，使用者選的 B 款，`titleWithMap()`）；不顯示 Photos。
- 入口頁／第二層：鼠尾草綠（--bg #f4f4f1、--sage #dfe9df、--ink #1d2b22）。Hero：三層同心圓環（::before）+ ✳（::after，旋轉 -15°）；第二層 hero 與第一層同尺寸（min-height 300）。
- 行程頁區塊區隔（方案 B）：FLIGHT、STAY 整條淺藍灰底 #eaf0f6，與白底段落交替；段落標題前一條 4px 深藍色條（不再用標題上方橫線）。左上只放「← TRAVEL」（原本 13px 灰字）。時間軸說明小字 `.it .ds` 15px。住 1 晚顯示「1 NIGHT」。點選單時暫停 scrollspy 約 1.2 秒，避免 STAY 被標成 NOTES。
- 兩層都加 `html{scrollbar-gutter:stable}`。
- 北海道圖示是使用者自己做的內嵌 SVG 日本國旗（trips.js 的 `JP` 變數、入口頁 TRAVEL 陣列）。
- 視覺要和朋友網站 troyyan.com 不同。

## 待辦
- [x] 已部署並實測（天氣、匯率正常）；已加免密碼分享連結 `#k=<密碼>`。
- [ ] 範例飯店「札幌○○飯店」改成真實資料；填 `people`。
- [ ] 待確認事項與備選清單待使用者逐項確認。
- [ ] `tzOffsetHours` 只認得少數時區，非亞洲旅程需改用 Intl 計算。
