---
title: PostgreSQL 資料庫維運：從開起來，到停掉會自己告警
date: 2026-12-28
tags:
  - PostgreSQL
  - 資料庫
  - Docker
  - DevSecOps
  - 網工班
draft: false
---

> 接手一座存「課程評論」的資料庫：把它開起來、交出連線資訊、管權限、加快查詢、救回誤刪的資料、找出誰卡住誰，最後讓它停掉時自己告警。全部在 GitHub Codespaces 裡做，共 52 個動作。文中的數字都是我自己量到的。

## 整套系統長什麼樣子

![[DevSecOps/images/postgres-architecture.svg|課程系統架構重畫]]

應用程式由開發團隊負責，我負責的是虛線裡面：資料庫本身，還有操作、備份、監控它的服務。

## 老師的板書：搭建與連線

![[DevSecOps/images/whiteboard-1228-postgres-connect.svg|12／28 搭建與連線板書重畫]]

三個名詞由大到小：**PostgreSQL 伺服器**裡可以有很多個 **Database**，每個 Database 裡可以有很多張 **table**。這次的 Database 和 table 剛好都叫 `reviews`，看指令時要分清楚是哪一個。

> 板書在 Database 旁邊寫了 schema。MySQL 裡兩個是同一件事；PostgreSQL 的 schema 則是 Database 裡面再分的一層，沒指定時用的是 `public`。

## 一、把資料庫開起來

`compose.yaml` 裡最重要的三個設定：

```yaml
services:
  cxcxc-db:
    image: postgres:18.7                      # 固定版本
    environment:
      POSTGRES_DB: reviews
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD} # 密碼從 .env 讀
    volumes:
      - db-data:/var/lib/postgresql           # 資料放在容器外面
    healthcheck:                              # 確認真的能連
      test: ["CMD-SHELL", "pg_isready -U postgres -d reviews"]
```

| 設定 | 少了會怎樣 |
| --- | --- |
| 固定版本 | 下次重建可能換成別的版本 |
| 資料卷 | 容器一刪，資料就沒了 |
| 健康檢查 | 只知道程式有跑，不知道能不能連 |

密碼放在 `.env`，再用 `git status --short` 確認它沒有出現在清單裡，代表不會被送上 GitHub。如果還要自己 build 映像檔，也要寫進 `.dockerignore`，不然密碼可能被一起包進去。

## 二、交出連得上的連線資訊

我用 pgAdmin 從**另一個容器**連進去，因為在資料庫容器裡自己連自己，證明不了別人連得到。

| 項目 | 填什麼 |
| --- | --- |
| 主機 | `cxcxc-db`（compose 的服務名稱） |
| 埠 | `5432` |
| 資料庫 | `reviews` |
| 帳號 | 應用程式專用帳號，不是 `postgres` |
| 密碼 | 用安全的方式另外給，不寫在同一份文件 |

> [!warning] 主機不能填 localhost
> 對 pgAdmin 來說，`localhost` 是它自己的容器，不是資料庫。

## 三、管好資料和權限

### CRUD：對資料做的四件事

| 步驟 | SQL | 要注意 |
| --- | --- | --- |
| 建表 | `CREATE TABLE` | 規則寫在表上（必填、只能填哪些值），不管誰寫入都要遵守 |
| 新增 | `INSERT` | 有預設值的欄位不用自己填 |
| 查詢 | `SELECT` | 用 `WHERE` 篩出要的資料 |
| 更新 | `UPDATE` | 沒寫 `WHERE` 會改掉整張表 |
| 刪除 | `DELETE` | 沒寫 `WHERE` 會刪掉整張表 |

刪除之前先打 `BEGIN`，就有反悔的機會：

```mermaid
flowchart LR
  B["BEGIN<br/>開始交易"] --> D["DELETE<br/>先刪刪看"] --> Q{"筆數對嗎？"}
  Q -->|"對"| C["COMMIT<br/>確認，真的刪掉"]
  Q -->|"不對"| R["ROLLBACK<br/>取消，資料回來"]
```

我故意忘記寫 `WHERE`，三筆評論刪到剩 0 筆，`ROLLBACK` 之後又回到 3 筆。

### 權限：應用程式只拿需要的

```sql
CREATE ROLE cxcxc_app LOGIN PASSWORD '自己設一組密碼';
GRANT SELECT, INSERT, UPDATE ON reviews TO cxcxc_app;
```

不給 `DELETE`，不要的評論改成「隱藏」就好。設完要測**不該做的事會不會被擋**：用 `cxcxc_app` 執行 `DROP TABLE reviews;`，出現 `must be owner of table reviews` 才算成功。

## 四、資料變多，用索引加快

放進 100 萬筆評論後，查「某門課最新的 20 則」要把整張表讀完。加上索引：

```sql
CREATE INDEX reviews_course_created_idx ON reviews (course, created_at);
```

| 我的實測 | 加索引前 | 加索引後 |
| --- | --- | --- |
| 資料庫怎麼找 | `Parallel Seq Scan`，整張表讀完 | `Index Scan Backward`，直接找到 |
| 單次查詢 | 269.084 毫秒 | 0.069 毫秒 |
| 10 人同時查，平均等待 | 1,575.396 毫秒 | 0.935 毫秒 |
| 10 人同時查，每秒完成 | 6.35 次 | 10,692 次 |

單次查詢看 `EXPLAIN ANALYZE`，多人同時查用 `pgbench`。前後要用同樣的查詢、人數和時間，才能比較。

**索引不是萬能的。** 用 `LIKE '%架構圖%'` 找內容中間的字，還是整張表讀完，花了 325.867 毫秒，因為這個索引只照課程和時間排。

### 索引也有代價

- **占空間**：資料 189 MB，索引 52 MB。
- **可能拖慢寫入**：每寫一筆，所有索引都要更新。不過我多加 4 個索引後，每秒寫入從 3,853 筆變成 3,901 筆，**沒有測到變慢**；講義的示範是慢了約 13%。我只各測 10 秒，差距可能被機器本身的快慢蓋過，要下結論得多測幾次。

### 上線中的網站要用 CONCURRENTLY

| 建索引的方式 | 建索引花多久 | 同時寫一筆評論要等多久 |
| --- | --- | --- |
| `CREATE INDEX` | 27.2 秒 | **25.2 秒** |
| `CREATE INDEX CONCURRENTLY` | 26.6 秒 | **0.312 秒** |

一般做法會擋住寫入，使用者送出評論就一直轉。`CONCURRENTLY` 不能和別的指令一起執行，中途取消會留下不能用的索引，要先刪掉再重建。

最後查 `pg_stat_user_indexes`，看每個索引被用過幾次：`reviews_course_created_idx` 用了 106,589 次，練習時加的 5 個只有 0 到 1 次，就刪掉了。主鍵的索引次數少也不能刪，它負責保證編號不重複。

## 五、誤刪後，用備份救回來

資料卷只防得了**容器被刪**，防不了有人下 `DROP TABLE`。這時候要靠備份。

```bash
docker compose exec cxcxc-db pg_dump -U postgres -Fc -f /backup/reviews.dump reviews
docker compose exec cxcxc-db pg_restore -U postgres -d reviews /backup/reviews.dump
docker compose exec cxcxc-db psql -U postgres -d reviews -c "ANALYZE reviews;"
```

```mermaid
flowchart LR
  A["做備份<br/>13 MB"] --> B["又新增 3 筆<br/>共 1,000,010 筆"] --> C["整張表被刪"] --> D["從備份還原<br/>1,000,007 筆"]
  D -.-> E["備份後的 3 筆<br/>救不回來"]
```

**備份只能回到備份的那一刻。** 所以多久備份一次，就是在決定最多能接受掉多少資料。還原後要跑 `ANALYZE`，因為還原不會帶回查詢用的統計資料，少了它查詢會很慢。

### 換一座資料庫也要還原得起來

我另外開一座全新的資料庫演練，順序是：

1. 用 `pg_dumpall --globals-only` 另外備份**帳號**，因為帳號不在 `reviews` 的備份裡。
2. 新資料庫**先還原帳號，再還原資料**。順序反過來會出現 `role "cxcxc_app" does not exist`。
3. 用 `cxcxc_app` 連進去查，也是 1,000,007 筆，才算真的能用。

帳號備份檔裡有密碼雜湊，不能進 Git。正式環境的備份也要另存一份到別台主機，不然主機壞了會一起不見。

## 六、系統很慢，找出原因

### 卡住了：誰擋住誰

我用 `postgres` 開了交易、改一筆評論卻不結束，再用 `cxcxc_app` 改同一筆，它就一直等。

```sql
SELECT w.pid AS waiting_pid, w.usename AS waiting_user,
       b.pid AS blocking_pid, b.state AS blocking_state
FROM pg_stat_activity w
JOIN pg_stat_activity b ON b.pid = ANY(pg_blocking_pids(w.pid));
```

看到對方是 `idle in transaction`，意思是交易開著卻沒在做事。用 `pg_terminate_backend()` 中斷 **`blocking_pid`** 之後，等待的更新馬上完成，前後共等了 11.3 秒。中斷會取消對方還沒完成的修改，所以動手前要先確認那個連線在做什麼。

### 整體很慢：先改哪一個查詢

`pg_stat_statements` 會累計每種查詢的次數和時間：

| 查詢 | 次數 | 單次 | 總共 | 該怎麼改 |
| --- | --- | --- | --- | --- |
| 最新 20 則 | 98,777 | 0.05 毫秒 | **4,548 毫秒** | 不慢但次數多，減少查詢次數，例如暫存結果 |
| 關鍵字搜尋 | 5 | **269.70 毫秒** | 1,348 毫秒 | 單次就慢，改查詢方式或換適合的索引 |

只看單次時間，會以為關鍵字搜尋最嚴重；看總時間，最占資源的其實是很快但一直被查的那一個。

## 七、資料庫一停，自己告警

```mermaid
flowchart LR
  DB["cxcxc-db"] --> E["exporter<br/>把狀態變成數字<br/>pg_up = 1 或 0"] --> P["Prometheus<br/>每 5 秒拿一次"] --> A["pg_up = 0<br/>持續 30 秒就告警"]
```

監控用自己的帳號 `cxcxc_monitor`，只給 `pg_monitor` 權限，看得到狀態，看不到評論內容。

我把資料庫停掉再打開，告警的變化是：

```mermaid
flowchart LR
  I["INACTIVE<br/>正常"] -->|"停掉資料庫"| W["PENDING<br/>發現了，先觀察"] -->|"超過 30 秒"| F["FIRING<br/>正式告警"] -->|"資料庫恢復"| I2["INACTIVE<br/>解除"]
```

等 30 秒是為了避開短暫重開造成的假警報。這裡只做到 Prometheus 頁面上看得到告警，還沒有接通知。

## 我踩到的雷

| 看到什麼 | 原因與處理 |
| --- | --- |
| `DELETE: command not found` | SQL 貼到終端機了。SQL 要貼在 pgAdmin 的 Query Tool |
| 建索引出現 `already exists` | 舊的還沒刪。先 `DROP INDEX`，再重建 |
| 中斷連線後還是卡住 | 我中斷到等待的 `waiting_pid`。要中斷的是擋路的 `blocking_pid` |
| 貼上 `compose.yaml` 後設定跑掉 | 多了縮排，`command` 那行跑到錯的位置。YAML 靠空格分層，貼完要對齊檢查 |
| `container_name already defined` | 同一個設定重複出現，把多的那份刪掉 |
| 帳號打成 `postages` | 正確是 `postgres`，登入失敗先檢查拼字 |
| `cxcxc_app` 連不上 | 密碼打錯，重新輸入 |
| 查 `pg_stat_statements` 是空的 | 我用的是 `cxcxc_app`，它看不到別人的查詢內容。換成 `postgres` 就有了 |

連錯帳號很容易發生，執行前先看查詢視窗最上面寫的是哪個帳號。

## 老師的總複習：八個重點

![[DevSecOps/images/whiteboard-1228-postgres-review.svg|12／28 總複習板書重畫]]

> 標題照板書抄，卡片裡的說明有一部分是依實作補上的。第 ⑧ 點的「用戶的再次訪問」，就是第五節最後用 `cxcxc_app` 連進新資料庫核對的那一步：資料回來了，用戶也要能再連進來，還原才算完成。

板書有兩個地方超出這次的實作，是上 AWS 之後才會用到的：

| | 這次的做法 | 換成 RDS |
| --- | --- | --- |
| 登入 | 資料庫帳號加密碼 | 可以用 **IAM 驗證**，拿 15 分鐘有效的 token 登入，不用保存長期密碼 |
| 還原 | `pg_dump`，只能回到備份那一刻 | **Point In Time**，在保留期限內可以指定時間，還原成一座新的資料庫 |

上面第五節沒救回來的那 3 筆，就是 Point In Time 要解決的問題，實作在 [[AWS/07 Amazon RDS 把資料庫搬上雲|Amazon RDS 筆記]]。說明文件：[RDS 的 IAM 驗證](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.html)、[還原到指定時間](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html)。

## 做完要收的東西

- `docker compose down` 收掉服務，**不要加 `-v`**，加了會連資料卷一起刪掉。
- 到 [github.com/codespaces](https://github.com/codespaces) 停止 Codespace，不然會繼續用掉免費額度。

## 一句話

資料放容器外面 → 權限只給需要的 → 慢了先量再加索引 → 備份要真的還原過 → 停掉時自己先知道。

## 相關

- [[DevSecOps/09 Docker 容器應用封裝|Docker 容器應用封裝]]：容器和資料卷的基礎
- [[DevSecOps/12 自己寫 Dockerfile 打造網站服務|Dockerfile 與 compose]]：compose 怎麼把服務串起來
- [[DevSecOps/13 Prometheus 服務監控|Prometheus 服務監控]]：告警規則與狀態
- [[DevSecOps/07 不小心推出敏感檔的補救|不小心推出敏感檔的補救]]：`.env` 如果真的推上去了怎麼辦
- [[主題/DevSecOps|DevSecOps 主題頁]]
