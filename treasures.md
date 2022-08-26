##  treasures 寶物列表

## 異動紀錄
| 異動日期    | 動作  | 異動內容         | 異動人        |
| ---------- | ---- | -------------- | ------------ |
| 2022/05/14 | 新增  | 新建 table      | chih-tung    |


## TABLE COLUMNS
| 欄位名稱       | 資料型別       | Keys | 允許空值 | 預設值         | 欄位備註              |
| ------------- | ------------ | ---- | ------- | ------------- | -------------------- |
| id            | BigInt       | pk   | N       |               | 流水號                |
| owner         | varchar(255) | fk   | N       |               | 寶物持有者 <br /> [players](https://github.com/kurt6783/lineage/wiki/players).id  |
| product       | varchar(255) |      | N       |               | 寶物名稱              |
| selling_price | Int          |      | Y       |               | 寶物售價              |
| created_at    | DateTime     |      | Y       |               | 新增時間              |
| updated_at    | DateTime     |      | Y       |               | 異動時間              |
| title         | varchar(255) |      | N       | ''            | _(暫無使用)_          |
| status        | Int          |      | N       | 0             | 寶物狀態 <br /> 0：登記中, 1：販售中, 2：已售出, 3：分鑽中, 4：結案 |
| boss_name     | varchar(255) |      | Y       |               | 怪物名稱              |
| deadline      | DateTime     |      | Y       |               | 最後補登時間           |
| kill_at       | DateTime     |      | Y       |               | 擊殺時間              |
| description   | varchar(300) |      | Y       |               | 備註，Line公告內容     |
| players       | text         |      | Y       |               | 參與人員清單 json格式 <br /> [players](https://github.com/kurt6783/lineage/wiki/players).id |
| creator_id    | varchar(10)  |      | Y       |               | 新增人 <br /> admin_users.id |
| updater_id    | varchar(10)  |      | Y       |               | 異動人 <br /> admin_users.id |
| accountant_id | Int          |      | Y       |               | 收鑽者 <br /> admin_users.id |
| sell_at       | DateTime     |      | Y       |               | 販售時間              |