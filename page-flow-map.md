# 頁面與功能流程對照

本文件整理現有 web 端頁面與實際功能，作為 React 路由與頁面拆分依據。

## 登入流程

1. [web/index.html](../web/index.html) 作為登入入口。
2. [web/js/index.js](../web/js/index.js) 送出 `/login`。
3. 登入成功後寫入 cookie：`session`、`id`、`name`。
4. 依角色導向員工首頁或主管頁面。

## 員工流程

### 首頁

- 頁面：`web/employee/employeeMain.html`
- 功能：顯示導覽與基本說明
- 對應腳本：`web/js/employeeMain.js`

### 請假

- 頁面：`web/employee/leave.html`
- 功能：輸入假別、日期、時間、事由並送出
- 對應腳本：`web/js/employeeleave.js`
- 主要 API：`/quota`、`/dayoff`、`/request`

### 個人資訊

- 頁面：`web/employee/information.html`
- 功能：查詢特休配額與年度假別統計
- 對應腳本：`web/js/employeeInformation.js`
- 主要 API：`/quota`、`/dayoff`

### 打卡

- 頁面：`web/employee/checkIn.html`
- 功能：上班打卡、下班打卡、查看當日紀錄
- 對應腳本：`web/js/employeeCheckIn.js`
- 主要 API：`/clockin`

### 請假紀錄

- 頁面：`web/employee/documental.html`
- 功能：查詢個人假單並依狀態分類
- 對應腳本：`web/js/employeeDocumental.js`
- 主要 API：`/empquery`

### 行事曆

- 頁面：`web/employee/calendar.html`
- 功能：查看行事曆資訊與外部嵌入內容
- 對應腳本：`web/js/employeeCalendar.js`

## 管理者流程

### 審核

- 頁面：`web/admin/review.html`
- 功能：查看待審假單並核准/拒絕
- 對應腳本：`web/js/adminReview.js`
- 主要 API：`/query`、`/permit`

### 人員管理

- 頁面：`web/admin/personnel.html`
- 功能：查詢員工與主管清單、分類、刪除
- 對應腳本：`web/js/adminPersonnel.js`
- 主要 API：`/users`、`/delete`

### 新增員工

- 頁面：`web/admin/maintain.html`
- 功能：新增員工帳號並初始化資料
- 對應腳本：`web/js/adminMaintain.js`
- 主要 API：`/register`

### 假別資訊維護

- 頁面：`web/admin/information.html`
- 功能：查詢員工年度假別、同步、手動修正
- 對應腳本：`web/js/adminInformation.js`
- 主要 API：`/quota`、`/dayoff`、`/sync`、`/modify`

### 已審紀錄

- 頁面：`web/admin/log.html`
- 功能：查詢已審假單、修改、刪除
- 對應腳本：`web/js/adminLog.js`
- 主要 API：`/approved`、`/tmodify`

### 報表

- 頁面：`web/admin/record.html`
- 功能：產生打卡報表
- 對應腳本：`web/js/adminRecord.js`
- 主要 API：`/clrecord`

- 頁面：`web/admin/calendar.html`
- 功能：產生行事曆報表
- 對應腳本：`web/js/adminCalendar.js`
- 主要 API：`/calendar`

## React 路由建議

1. `/login`
2. `/employee/dashboard`
3. `/employee/leave`
4. `/employee/info`
5. `/employee/checkin`
6. `/employee/history`
7. `/employee/calendar`
8. `/admin/review`
9. `/admin/employees`
10. `/admin/employees/new`
11. `/admin/leave-balance`
12. `/admin/approved`
13. `/admin/reports/clockin`
14. `/admin/reports/calendar`

## 元件共用建議

1. `AppLayout`
2. `AuthGuard`
3. `RoleGuard`
4. `LeaveForm`
5. `LeaveCard`
6. `DataTable`
7. `Pagination`
8. `DateRangePicker`
9. `TimePicker`
10. `ConfirmDialog`
11. `Toast` / `Alert`
