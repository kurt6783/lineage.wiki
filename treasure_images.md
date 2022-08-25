##  treasure_images 寶物相關圖片

## 異動紀錄
| 異動日期    | 動作  | 異動內容         | 異動人        |
| ---------- | ---- | -------------- | ------------ |
| 2022/08/24 | 新增  | 新建 table      | chih-tung    |


## TABLE COLUMNS
| 欄位名稱       | 資料型別       | Keys | 允許空值 | 預設值         | 欄位備註          |
| ------------- | ------------ | ---- | ------- | ------------- | ---------------  |
| id            | BigInt       | pk   | N       |               | 流水號            |
| treasure_id   | BigInt       | fk   | N       |               | 寶物 id <br /> [treasures](https://github.com/kurt6783/lineage/wiki/treasures).id |
| path          | varchar(300) |      | N       |               | 圖檔位置          |
| created_at    | DateTime     |      | N       |               | 新增時間          |
| updated_at    | DateTime     |      | N       |               | 異動時間          |