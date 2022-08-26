##  players 玩家角色列表

## 異動紀錄
| 異動日期    | 動作  | 異動內容         | 異動人        |
| ---------- | ---- | -------------- | ------------- |
| 2022/08/15 | 新增  | 新建 table      | kurt         |



## TABLE COLUMNS
| 欄位名稱       | 資料型別       | Keys | 允許空值 | 預設值         | 欄位備註              |
| ------------- | ------------ | ---- | ------- | ------------- | -------------------- |
| id            | BigInt       | pk   | N       |               | 流水號                |
| name          | varchar(255) |      | N       |               | 角色遊戲ID            |
| profession    | varchar(255) |      | N       |               | 職業 <br /> 王族, 騎士, 黑妖, 妖精, 法師  |
| blood_alliance| varchar(255) |      | N       |               | 血盟 <br /> 鳥盟, 夜雨 |
| created_at    | DateTime     |      | Y       |               | 新增時間              |
| updated_at    | DateTime     |      | Y       |               | 異動時間              |