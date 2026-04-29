# 資料模型與狀態流對照

本文件整理現有系統最重要的資料結構與狀態流，目的是讓 React 前端與後端服務在資料語意上保持一致。

## 核心資料模型

### userinfo

- `id`
- `pwd`
- `type`
- `email`
- `name`
- `joinTime`
- `mgroup`
- `permit`

### logininfo

- `id`
- `sKey`
- `createTime`

### dayoffinfo

- `id`
- `year`
- `annual`
- `personal`
- `care`
- `sick`
- `wedding`
- `funeral`
- `birth`
- `pcheckup`
- `miscarriage`
- `paternity`
- `maternity`
- `official`
- `typhoon`
- `other`
- `total`

### requestquery

- `serialnum`
- `id`
- `name`
- `type`
- `start`
- `end`
- `mgroup`
- `state`
- `year`
- `month`
- `totalTime`
- `reason`

### clockinrecord

- `id`
- `name`
- `date`
- `num`
- `clockin`
- `clockout`

## 狀態流

### 請假單狀態

1. `0`：待審
2. `1`：通過
3. `-1`：拒絕

### 打卡狀態

1. `type=0`：查詢
2. `type=1`：上班打卡
3. `type=-1`：下班打卡

### 權限狀態

1. `employee`：員工操作範圍
2. `admin`：主管與管理維護範圍
3. `root`：初始化與高權限操作

## React 狀態建議

### auth state

- `userId`
- `name`
- `accountType`
- `sessionKey`
- `isAuthenticated`

### leave state

- `requests`
- `pendingRequests`
- `approvedRequests`
- `rejectedRequests`
- `dayoffSummary`
- `quotaSummary`

### admin state

- `employeeList`
- `selectedEmployee`
- `currentYear`
- `currentMonth`
- `reportStatus`

### ui state

- `loading`
- `error`
- `toast`
- `dialog`
- `pagination`

## 資料同步原則

1. 請假申請應先計算 totalTime，再決定是否送審。
2. 假單核准後需同步年度假別統計。
3. 修改或刪除已審假單後需重算當年度假別資料。
4. 管理者手動修正資料後要能立刻反映在查詢畫面。
