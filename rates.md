##  rates 分鑽比例

## 異動紀錄
| 異動日期    | 動作  | 異動內容         | 異動人        |
| ---------- | ---- | -------------- | ------------- |
| 2022/08/21 | 新增  | 新建 table      | kurt         |



## TABLE COLUMNS
| 欄位名稱       | 資料型別       | Keys | 允許空值 | 預設值         | 欄位備註              |
| ------------- | ------------ | ---- | ------- | ------------- | -------------------- |
| id            | BigInt       | pk   | N       |               | 流水號                |
| name          | varchar(255) |      | N       |               | 項目                  |
| proportion    | Int          |      | N       |               | 職業 <br /> 王族, 騎士, 黑妖, 妖精, 法師  |
| created_at    | DateTime     |      | Y       |               | 新增時間              |
| creator_id    | varchar(10)  |      | Y       |               | 新增人 <br /> admin_users.id |
| updated_at    | DateTime     |      | Y       |               | 異動時間              |
| updater_id    | varchar(10)  |      | Y       |               | 異動人 <br /> admin_users.id |