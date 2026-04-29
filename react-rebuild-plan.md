# React 重構準備文件

本文件是給後續 React 開發用的起手式，目的不是改寫現有系統，而是先把共通結構與重構邊界定義清楚。

## 重構目標

1. 保留現有業務行為。
2. 將多頁式 jQuery 頁面拆成 React 頁面與共用元件。
3. 把 API 呼叫與驗證邏輯集中到 service layer。
4. 把權限控制、導頁與 session 檢查集中處理。

## 建議專案結構

```text
src/
  app/
  components/
  features/
    auth/
    employee/
    admin/
    reports/
    calendar/
  services/
  hooks/
  types/
  utils/
  styles/
```

## 建議的分層

### 1. app 層

- 路由設定
- 全域 Provider
- 全域通知與錯誤處理

### 2. features 層

- auth：登入、session、權限判斷
- employee：請假、個人資訊、打卡、紀錄、行事曆
- admin：審核、人員管理、已審紀錄、報表、維護

### 3. services 層

- 封裝 fetch / axios
- 處理 request body 與回傳格式
- 統一錯誤處理與狀態碼檢查

### 4. components 層

- 可重用 UI 元件
- 表單元件
- 列表與分頁元件
- Modal 與確認對話框

## 優先開發順序

1. 登入與權限。
2. 員工請假與個人查詢。
3. 主管審核。
4. 人員管理與假別維護。
5. 打卡與報表。
6. 行事曆與同步。

## 必須保留的資料欄位

1. `account`
2. `cookie`
3. `sessionKey`
4. `accountType`
5. `name`
6. `serialnum`
7. `year`
8. `month`
9. `type`
10. `state`

## 可重用的表單驗證規則

1. 請假時間必須符合既有時段規則。
2. 假別需使用固定選單，不接受任意輸入。
3. 事由不可為空白。
4. root 登入需額外 2FA。
5. 所有頁面進入時需先驗證 session。

## 後續可拆的共用模組

1. `useAuth`
2. `useSessionCheck`
3. `useLeaveBalance`
4. `useLeaveRequests`
5. `useClockIn`
6. `useReportDownloader`
7. `useEmployeeDirectory`
8. `useModalState`

## 與原系統的相容性原則

1. 先維持 API 既有欄位名稱，不急著改後端契約。
2. 先維持 cookie 驗證模式，等前後端切換穩定後再評估 token 化。
3. 先把頁面對應做好，再做視覺與互動優化。
