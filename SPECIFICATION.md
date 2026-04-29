# 請假系統系統需求書與功能需求書

版本：2026-04-30
範圍：目前 workspace 內的 server 與 web 實作
用途：作為後續 React 重構、API 對接、驗收測試與需求對齊基準

---

## 1. 文件目的

本文件整理現有請假系統的實作內容，將現況系統拆成可理解、可驗收、可重構的需求描述。內容包含：

1. 現有檔案責任盤點
2. 系統角色與邊界
3. 功能需求與流程需求
4. API 現況行為
5. 資料與儲存需求
6. React 重構時需要保留的行為與可重組的模組

本文件以「現況實作」為基礎，不把尚未接入入口或未完成的功能誤寫成已上線功能。

---

## 2. 系統總覽

### 2.1 系統定位

這是一套企業內部請假與打卡管理系統，核心用途如下：

1. 員工登入、送出請假申請、查詢自己的假單與假別統計、進行打卡、查看行事曆。
2. 主管或管理者審核假單、維護員工資料、查詢已審假單、輸出打卡與行事曆報表。
3. root 帳號可做系統初始化與 2FA 驗證登入。

### 2.2 現有技術邊界

1. 後端：Node.js、Express、TypeScript、better-sqlite3、nodemailer、exceljs。
2. 前端：靜態 HTML + jQuery + AJAX，多頁式架構。
3. 資料庫：SQLite，主檔案為 loginDatabase.db。
4. 報表：Excel 檔案輸出至本機目錄。
5. 行事曆：依政府辦公日曆 JSON 與外部抓取程序生成。

### 2.3 系統角色

1. employee：員工，能請假、查詢、打卡、查看個人資訊。
2. admin：主管/管理者，能審核、查詢、維護人員、產生報表、同步資料。
3. root：系統最高權限，能登入並初始化年度資料，登入時需 2FA。

---

## 3. 現有檔案盤點

### 3.1 server

#### 3.1.1 啟動與設定

1. server/src/main.ts：Express 啟動入口，註冊共通 middleware、動態載入系統路由、啟動 3000 埠。
2. server/package.json：後端依賴清單與 TypeScript 建置依賴。
3. server/tsconfig.json：TypeScript 編譯設定。
4. server/docker-compose.yaml：後端容器啟動設定。
5. server/Dockerfile：後端映像建置設定。
6. server/CHANGELOG.md：變更紀錄。
7. server/conf/API.md：API 說明文件。
8. server/conf/cheatsheet.md：操作備忘文件。

#### 3.1.2 plugins

1. server/src/plugins/sql.ts：SQLite 核心資料存取與業務邏輯聚合，包含登入、請假、假別統計、打卡、報表資料來源。
2. server/src/plugins/checkvalid.ts：請求欄位存在性檢查。
3. server/src/plugins/anti_SQLI.ts：簡易 SQL Injection 偵測與阻擋。
4. server/src/plugins/mailer.ts：SMTP 寄信器。
5. server/src/plugins/logger.ts：日誌輸出。
6. server/src/plugins/dayoff_calculate.ts：請假時數計算。
7. server/src/plugins/dayoff_calendar.ts：行事曆 Excel 產生。
8. server/src/plugins/dayoff_reader.ts：政府辦公日曆 JSON 抓取與寫入。
9. server/src/plugins/clockin_excel.ts：打卡 Excel 產生。

#### 3.1.3 system

1. server/src/system/login.ts：登入。
2. server/src/system/session.ts：Session 驗證。
3. server/src/system/users.ts：使用者清單。
4. server/src/system/register.ts：新增員工。
5. server/src/system/delete.ts：刪除帳號。
6. server/src/system/request.ts：送出請假申請。
7. server/src/system/query.ts：待審假單查詢。
8. server/src/system/permit.ts：核准/拒絕假單。
9. server/src/system/approved.ts：已審假單查詢。
10. server/src/system/empquery.ts：個人假單查詢。
11. server/src/system/dayoff.ts：年度假別已用時數查詢。
12. server/src/system/quota.ts：特休配額查詢。
13. server/src/system/modify.ts：年度假別統計手動修正。
14. server/src/system/tmodify.ts：單筆已審假單修改/刪除。
15. server/src/system/init.ts：年度資料初始化。
16. server/src/system/clockin.ts：打卡/查詢。
17. server/src/system/clrecord.ts：打卡報表輸出。
18. server/src/system/calendar.ts：行事曆報表輸出。
19. server/src/system/sync.ts：依假單重算年度統計。
20. server/src/system/api.ts：辦公日曆 JSON 回傳。

#### 3.1.4 types 與模板

1. server/src/types/types.ts：TypeScript 型別定義，包含 userinfo、logininfo、dayoffinfo、requestquery、clockinrecord、dayofftype。
2. server/src/templates/templates.ts：信件或 HTML 模板集合。
3. server/src/templates/admin_templates.ts：管理者相關模板。

### 3.2 web

#### 3.2.1 靜態頁面

1. web/index.html：登入頁。
2. web/employee/employeeMain.html：員工首頁。
3. web/employee/leave.html：員工請假申請頁。
4. web/employee/information.html：員工個人資訊頁。
5. web/employee/checkIn.html：員工打卡頁。
6. web/employee/documental.html：員工請假紀錄頁。
7. web/employee/calendar.html：員工行事曆頁。
8. web/employee/navbar.html：員工導覽列。
9. web/admin/review.html：主管審核頁。
10. web/admin/personnel.html：員工/主管名單維護頁。
11. web/admin/maintain.html：新增員工頁。
12. web/admin/information.html：管理者查詢員工假別資訊頁。
13. web/admin/record.html：打卡報表頁。
14. web/admin/calendar.html：行事曆報表頁。
15. web/admin/log.html：已審假單頁。
16. web/admin/navbar.html：主管導覽列。

#### 3.2.2 JavaScript 邏輯

1. web/js/index.js：登入流程與權限導向。
2. web/js/cookieOperation.js：cookie 讀寫與 Session 驗證。
3. web/js/employeeMain.js：員工首頁載入邏輯。
4. web/js/employeeleave.js：請假表單驗證與送出。
5. web/js/employeeInformation.js：員工假別資訊查詢。
6. web/js/employeeCheckIn.js：員工打卡查詢與送出。
7. web/js/employeeDocumental.js：員工假單查詢與分類顯示。
8. web/js/employeeCalendar.js：員工行事曆頁邏輯。
9. web/js/employeeNavbar.js：員工導覽列行為。
10. web/js/adminReview.js：待審假單卡片與審核動作。
11. web/js/adminPersonnel.js：名單查詢、篩選、刪除。
12. web/js/adminMaintain.js：新增員工表單送出。
13. web/js/adminInformation.js：查詢/同步/修正員工假別資訊。
14. web/js/adminLog.js：已審假單查詢、修改、刪除。
15. web/js/adminRecord.js：打卡報表下載。
16. web/js/adminCalendar.js：行事曆報表下載。
17. web/js/adminNavbar.js：主管導覽列行為。
18. web/js/calendar.js：共用行事曆頁邏輯。
19. web/js/jquery-3.7.1.min.js：第三方函式庫。

#### 3.2.3 樣式與資源

1. web/css/\*.css：員工與管理者各頁樣式。
2. web/img/：Logo、圖示與說明圖片。
3. web/nginx.conf：網站反向代理設定。
4. web/run.bat：Windows 啟動腳本。
5. web/docker-compose.yaml：網站容器設定。
6. web/Dockerfile：網站映像建置設定。
7. web/logs/：網站端日誌資料夾。

---

## 4. 系統需求

### 4.1 功能性需求總則

1. 系統必須支援員工、主管、root 三種權限。
2. 系統必須支援登入後以 cookie 維持 session 狀態。
3. 系統必須支援請假、審核、查詢、打卡、報表與年度統計。
4. 系統必須支援依年度管理假別時數。
5. 系統必須支援寄信通知。

### 4.2 非功能性需求總則

1. 現況系統以瀏覽器靜態頁面操作為主，前端應可被 React 重構成 SPA 或多頁式前端。
2. 後端 API 以 JSON 為主要資料交換格式。
3. 必須保留現有權限邏輯、欄位命名與回傳格式，避免前端重構時需要同時大改後端。
4. 必須能識別已知安全風險，並在重構時優先處理。

---

## 5. 功能需求詳述

### 5.1 登入與 Session

#### 5.1.1 登入需求

1. 使用者可輸入帳號與密碼登入。
2. root 帳號登入時必須額外輸入 2FA 驗證碼。
3. 登入成功後系統必須回傳 sessionKey、accountType、name。
4. 前端必須寫入 session、id、name 三個 cookie。
5. 登入後依 accountType 導向不同首頁：employee 進入員工首頁，admin 進入主管審核頁。

#### 5.1.2 Session 驗證需求

1. 前端進入多數頁面時必須先驗證 session 是否有效。
2. 驗證失敗時必須導回登入頁，並提示重新登入。
3. 後端驗證失敗時必須回傳 403。

### 5.2 員工請假

#### 5.2.1 送出請假需求

1. 員工必須能送出假單。
2. 請假資料至少包含：account、cookie、type、reason、start、end。
3. type 必須符合系統定義的假別集合：特休假、事假、家庭照顧假、病假、婚假、喪假、分娩假、產檢假、流產假、陪產假、產假、公假、停班停課、其他。
4. reason 去除空白後不得為空。
5. start 與 end 必須為有效時間格式，且分鐘僅能為 00 或 30。
6. 時間必須落在 08:30 到 17:30 的範圍內；08:00 不允許。
7. 系統必須根據起訖時間計算 totalTime。
8. 若該員工 permit=0，系統必須自動核准。
9. 若該員工 permit=1，系統必須送出主管審核通知信。

#### 5.2.2 個人請假紀錄需求

1. 員工必須可依年度查詢自己的請假紀錄。
2. 紀錄必須依 state 分成待審、通過、拒絕三類顯示。
3. 每筆請假紀錄至少顯示假別、起訖時間、原因、狀態與時數。

#### 5.2.3 假別統計與特休需求

1. 員工必須可查詢某年度的假別已用時數。
2. 員工必須可查詢特休配額。
3. 若入職未滿一年，系統必須支援分上下半年顯示。
4. 管理者可代查指定員工資料。

### 5.3 審核流程

#### 5.3.1 待審清單需求

1. 主管必須可查詢待審假單。
2. 待審清單以 state=0 為準。
3. 清單必須至少顯示員工、假別、起訖時間、原因與序號。

#### 5.3.2 核准與拒絕需求

1. 主管必須可核准或拒絕單筆假單。
2. 核准時系統必須更新年度假別統計。
3. 核准或拒絕後系統必須通知申請者。

#### 5.3.3 已審假單需求

1. 主管必須可查詢已審假單。
2. 查詢條件必須支援 user、year、month、limit。
3. 已審假單預設只顯示 state=1。

#### 5.3.4 已審假單維護需求

1. 主管必須可修改單筆已審假單。
2. 主管必須可刪除單筆已審假單。
3. 修改後系統必須重算 totalTime。
4. 修改後系統必須同步年度統計。

### 5.4 人員維護

#### 5.4.1 新增員工需求

1. 管理者必須可新增員工帳號。
2. 建立員工時必須輸入帳號、密碼、信箱、姓名、到職日、主管群組與是否需要審核。
3. 新增成功後系統必須初始化年度假別資料。
4. 新增成功後系統必須寄出開通信。
5. 預設 type 為 employee。

#### 5.4.2 員工名單需求

1. 管理者必須可查詢全員名單。
2. 名單必須支援 employee/admin 分頁或分類顯示。
3. 管理者必須可刪除帳號。

#### 5.4.3 年度假別手動修正需求

1. 管理者必須可手動修正指定員工指定年度的假別統計。
2. 修正內容必須以物件形式傳入。
3. 修正後資料必須回寫年度假別資料表。

### 5.5 打卡

#### 5.5.1 打卡需求

1. 員工必須可進行上班打卡與下班打卡。
2. 員工必須可查詢當日打卡紀錄。
3. 非查詢模式下，若時間早於工作時段或當日為非工作日，系統必須拒絕。
4. 打卡資料必須按日累積，且 num 依序遞增。
5. 實作中 18:00 後的打卡時間會被修正為 18:00。

#### 5.5.2 打卡報表需求

1. 管理者必須可輸出指定年月的打卡 Excel 報表。
2. 報表必須輸出到 clock 目錄。

### 5.6 行事曆與同步

#### 5.6.1 行事曆報表需求

1. 管理者必須可輸出指定年月的行事曆 Excel 報表。
2. 報表必須輸出到 calendars 目錄。

#### 5.6.2 假單同步需求

1. 管理者必須可依指定員工與年度重新同步假單統計。
2. 同步內容必須以該年度 state=1 的假單重新聚合。

#### 5.6.3 政府辦公日曆需求

1. 系統必須可取得年度辦公日曆 JSON。
2. 若本地不存在對應 JSON，系統必須自動下載。
3. 現況下 server/src/system/api.ts 有實作此功能，但入口檔沒有註冊為實際路由，屬於待接入功能。

---

## 6. API 需求與現況行為

### 6.1 共通規則

1. Base URL：http://eucan.ddns.net:3000
2. Content-Type：application/json
3. 必填欄位缺漏通常回傳 400
4. 驗證失敗通常回傳 403
5. 伺服器內部錯誤通常回傳 500

### 6.2 路由清單

1. POST /login：登入。
2. POST /session：驗證 session。
3. POST /users：查詢全員名單。
4. POST /register：新增帳號。
5. POST /delete：刪除帳號。
6. POST /request：新增請假單。
7. POST /query：查待審假單。
8. POST /permit：核准/拒絕假單。
9. POST /approved：查已審假單。
10. POST /dayoff：查年度假別已用時數。
11. POST /quota：查特休配額。
12. POST /empquery：查個人假單。
13. POST /modify：修正年度假別資料。
14. POST /tmodify：修改/刪除已審假單。
15. POST /init：初始化年度資料。
16. POST /clockin：打卡/查詢。
17. POST /clrecord：輸出打卡報表。
18. POST /calendar：輸出行事曆報表。
19. POST /sync：同步年度統計。
20. POST /api/:year：取得辦公日曆 JSON，但目前未由 main.ts 掛載。

### 6.3 路由行為摘要

#### 6.3.1 /login

1. 驗證 account、pwd。
2. root 登入時需要 twoFA，且會呼叫外部 2FA 驗證服務。
3. 成功時回傳 sessionKey、accountType、name。

#### 6.3.2 /session

1. 驗證 account 與 cookie。
2. 成功代表 cookie 有效。

#### 6.3.3 /users

1. 僅 admin 可查。
2. 用於名單頁。

#### 6.3.4 /register

1. 需 account、cookie、user、pwd、mail、name、date、mgroup、permit。
2. 寫入 userinfo 後初始化年度資料。
3. 寄出開通信。

#### 6.3.5 /delete

1. 非 employee 才可執行。
2. 刪除帳號本身。
3. 現況未做完整級聯清理。

#### 6.3.6 /request

1. 需 account、cookie、type、reason、start、end。
2. 驗證時間區間與假別。
3. 依 permit 決定自動核准或送審。

#### 6.3.7 /query

1. 回傳待審假單。
2. 可搭配前端顯示審核卡片。

#### 6.3.8 /permit

1. 需 serial number 與 permit 值。
2. 用於核准或拒絕。

#### 6.3.9 /approved

1. 可依 user、year、month、limit 篩選。
2. 回傳已審假單資料。

#### 6.3.10 /dayoff

1. 可查個人或指定員工的年度假別資料。
2. 當員工未滿一年時可分上下半年回傳。

#### 6.3.11 /quota

1. 依年資與年度計算特休配額。
2. 管理者可代查其他員工。

#### 6.3.12 /empquery

1. 查詢個人請假紀錄。
2. 以年度為主要篩選條件。

#### 6.3.13 /modify

1. 管理者可修正年度假別欄位。
2. data 需為物件。

#### 6.3.14 /tmodify

1. 管理者可修改或刪除單筆已審假單。
2. 修改時重新計算總時數。

#### 6.3.15 /init

1. 僅 root 可執行。
2. 初始化指定員工的年度資料。

#### 6.3.16 /clockin

1. type=0：查詢。
2. type=1：上班打卡。
3. type=-1：下班打卡。
4. 非查詢模式會檢查工作日與工作時段。

#### 6.3.17 /clrecord

1. 產生月打卡 Excel。
2. 供管理者下載或以外部方式取得。

#### 6.3.18 /calendar

1. 產生月行事曆 Excel。
2. 供管理者下載或以外部方式取得。

#### 6.3.19 /sync

1. 重算指定員工指定年度的年度統計。

#### 6.3.20 /api/:year

1. 回傳年度辦公日曆 JSON。
2. 本地不存在時會嘗試抓取。
3. 目前屬於未掛載路由，重構時應明確決定是否保留並接回入口。

---

## 7. 前端頁面需求

### 7.1 登入頁

1. 提供帳號與密碼輸入。
2. root 使用者需輸入 2FA。
3. 登入後導向員工或主管首頁。

### 7.2 員工頁面

1. 員工首頁：顯示基本導覽與制度說明。
2. 請假頁：可送出請假申請。
3. 個人資訊頁：可查看特休配額與已用時數。
4. 打卡頁：可上班/下班打卡並查看當日紀錄。
5. 請假紀錄頁：可依狀態分類查看自己的請假單。
6. 行事曆頁：可查看年度行事曆或外部嵌入資訊。

### 7.3 主管頁面

1. 審核頁：處理待審假單。
2. 人員管理頁：查詢、分類與刪除員工。
3. 新增員工頁：建立新帳號並初始化資料。
4. 員工假別資訊頁：查詢、同步與手動修正。
5. 已審假單頁：查詢、修改與刪除。
6. 打卡報表頁：指定年月匯出報表。
7. 行事曆報表頁：指定年月匯出行事曆。

---

## 8. 資料模型需求

### 8.1 userinfo

1. id：員工編號，主鍵。
2. pwd：密碼。
3. type：employee、admin、root。
4. email：電子郵件。
5. name：姓名。
6. joinTime：到職日。
7. mgroup：主管群組。
8. permit：是否需要審核。

### 8.2 logininfo

1. id：員工編號。
2. sKey：session key。
3. createTime：建立時間。

### 8.3 dayoffinfo

1. id：員工編號。
2. year：年度。
3. 各假別欄位：annual、personal、care、sick、wedding、funeral、birth、pcheckup、miscarriage、paternity、maternity、official、typhoon、other。
4. total：總計。

### 8.4 requestquery

1. serialnum：假單流水號。
2. id、name：申請者資訊。
3. type：假別。
4. start、end：起訖時間。
5. mgroup：主管群組。
6. state：0 待審、1 通過、-1 拒絕。
7. year、month：年月索引。
8. totalTime：總請假時數。
9. reason：事由。

### 8.5 clockinrecord

1. id、name：員工資訊。
2. date：日期。
3. num：同日序號。
4. clockin：上班時間。
5. clockout：下班時間。

---

## 9. 現況限制與風險

### 9.1 已知安全風險

1. SQL 風險偏高，現況有字串拼接式 SQL。
2. 密碼為明文驗證模式。
3. session key 缺乏簽章機制。
4. CORS 對外開放。
5. 外部 2FA 與郵件帳密依賴環境設定。

### 9.2 已知行為限制

1. 請假時間驗證只保證格式與時段，未完整處理跨日與起訖順序。
2. 刪除帳號未完整處理相關資料級聯清理。
3. 打卡時間晚於 18:00 會被修正，原始時間會失真。
4. /api/:year 功能未接入 main.ts。
5. 報表輸出主要依賴本機檔案與外部分享流程，不是完整前端下載體驗。

### 9.3 需求重構時的優先順序

1. 保持登入、session、請假、審核、打卡、報表六大主流程不變。
2. 把前端 jQuery 多頁式流程整理成 React 可重用元件。
3. 把共用驗證、錯誤處理、API 呼叫、權限導向抽成通用層。
4. 後端後續可逐步改成分層架構與更安全的資料存取方式。

---

## 10. React 開發準備建議

### 10.1 建議的前端資訊架構

1. auth：登入、session、權限導向。
2. employee：請假、個人資訊、打卡、個人紀錄、行事曆。
3. admin：審核、人員管理、已審紀錄、報表、假別維護。
4. shared：導覽列、表單元件、列表元件、對話框、日期時間選擇器、API client。

### 10.2 建議的頁面對應

1. LoginPage
2. EmployeeDashboard
3. LeaveRequestPage
4. LeaveHistoryPage
5. EmployeeInfoPage
6. ClockInPage
7. AdminDashboard
8. LeaveApprovalPage
9. EmployeeManagementPage
10. LeaveBalancePage
11. ReportPage

### 10.3 建議保留的 API 契約

1. 優先保留現有 request/response 欄位名稱，降低前端切換成本。
2. 保留 account、cookie、sessionKey、accountType、name 等核心欄位。
3. 保留 state、serialnum、year、month、type 等業務索引欄位。

### 10.4 重構優先順序

1. 先做登入與權限層。
2. 再做請假與個人查詢。
3. 接著做主管審核與人員管理。
4. 最後補報表、行事曆與同步工具頁。

---

## 11. 驗收視角的最小完整流程

1. 使用者可登入並建立有效 session。
2. 員工可送出請假單並在請假紀錄頁看到結果。
3. 主管可在待審頁核准或拒絕假單。
4. 管理者可查詢員工假別、修正資料與同步統計。
5. 員工可打卡並查看當日紀錄。
6. 管理者可輸出打卡與行事曆報表。
7. root 可登入並執行年度初始化。

---

## 12. 結論

現況系統已具備請假、審核、人員維護、打卡與報表輸出的完整核心流程，適合作為 React 重構的業務基準。下一階段最重要的是把現有流程整理成穩定的 API 契約、統一前端狀態管理，並優先處理安全性與資料一致性問題。
