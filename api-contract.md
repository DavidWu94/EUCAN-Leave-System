# API 合約與現況對照

本文件整理目前後端已實作的 API，供 React 前端建立 service layer 與型別定義使用。

## 共通規則

- Base URL：`http://eucan.ddns.net:3000`
- Content-Type：`application/json`
- 驗證失敗：通常回傳 403
- 欄位缺漏：通常回傳 400
- 伺服器錯誤：通常回傳 500
- 主要登入態：`account` + `cookie`

## API 一覽

| 路由            | 用途           | 主要欄位                                                            | 權限           | 前端用途            |
| --------------- | -------------- | ------------------------------------------------------------------- | -------------- | ------------------- |
| POST /login     | 登入           | account, pwd, cookie, twoFA                                         | 全部           | 取得 session 與導向 |
| POST /session   | 驗證 session   | account, cookie                                                     | 全部           | 頁面進入驗證        |
| POST /users     | 查詢全員名單   | account, cookie                                                     | admin          | 人員管理頁          |
| POST /register  | 新增帳號       | account, cookie, user, pwd, mail, name, date, mgroup, permit        | admin          | 新增員工頁          |
| POST /delete    | 刪除帳號       | account, cookie, user                                               | 非 employee    | 人員管理頁          |
| POST /request   | 送出請假       | account, cookie, type, reason, start, end                           | employee       | 請假申請頁          |
| POST /query     | 查待審假單     | account, cookie                                                     | 主管           | 審核頁              |
| POST /permit    | 核准/拒絕      | account, cookie, serialnum, permit                                  | 主管           | 審核頁              |
| POST /approved  | 查已審假單     | account, cookie, user, year, month, limit                           | admin          | 已審紀錄頁          |
| POST /dayoff    | 查年度已用時數 | account, cookie, year, user                                         | employee/admin | 假別資訊頁          |
| POST /quota     | 查特休配額     | account, cookie, year, user                                         | employee/admin | 假別資訊頁          |
| POST /empquery  | 查個人假單     | account, cookie, year                                               | employee       | 請假紀錄頁          |
| POST /modify    | 修正年度統計   | account, cookie, user, year, data                                   | admin          | 假別資訊維護頁      |
| POST /tmodify   | 修改/刪除假單  | account, cookie, serialnum, action, state, type, start, end, reason | admin          | 已審紀錄頁          |
| POST /init      | 初始化年度資料 | account, cookie, user, year                                         | root           | 系統維護            |
| POST /clockin   | 打卡/查詢      | account, cookie, type, day                                          | employee       | 打卡頁              |
| POST /clrecord  | 打卡報表       | account, cookie, year, month                                        | admin          | 打卡報表頁          |
| POST /calendar  | 行事曆報表     | account, cookie, year, month                                        | admin          | 行事曆報表頁        |
| POST /sync      | 重算年度統計   | account, cookie, user, year                                         | admin          | 假別資訊維護頁      |
| POST /api/:year | 辦公日曆 JSON  | account, cookie                                                     | 已登入         | 日期/假別計算       |

## React 端建議封裝

1. authService：`/login`、`/session`
2. employeeService：`/request`、`/empquery`、`/quota`、`/dayoff`、`/clockin`
3. adminService：`/users`、`/register`、`/delete`、`/query`、`/permit`、`/approved`、`/modify`、`/tmodify`、`/sync`
4. reportService：`/clrecord`、`/calendar`
5. calendarService：`/api/:year`

## 注意事項

- `server/src/system/api.ts` 已存在，但目前未由入口註冊，重構時要先決定是否正式接回。
- 前端目前依賴 cookie 儲存 `session`、`id`、`name`，React 版若改成 token 或集中式狀態，需保留向下相容策略。
