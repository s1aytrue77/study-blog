---
title: 今日觀念總整理：S3、VPC、EC2 與監控（12／21）
date: 2026-12-21
tags:
  - AWS
  - 雲端
  - 網工班
draft: false
---

> 12/21 的 AWS 課，白板講原理、下午實作把它們接起來。這篇把白板上的觀念整理成圖：用四塊積木架一個網站，**S3** 放檔案、**VPC** 管網路、**EC2** 跑程式、**CloudWatch** 負責監控。實作的每一步在 [[AWS/01 企業新事業部上雲 從專案到 VPC|單元 1～5]] 和 [[AWS/02 企業新事業部上雲 部署 EC2 到監控與收尾|單元 6～10]]。

## 課程架構圖：十支影片怎麼接起來

影片裡每一支都會「點亮」這張圖的一格。整個外框是 **① 事業部自己的 AWS 專案與預算**，所有東西都開在它裡面；主線從左到右把網站送到客人眼前，下面是一條「旁邊的線」負責監控與稽核。

![[course-architecture.svg|課程架構圖：十支影片怎麼接起來]]

架構圖的編號和講義的章節對照（架構圖是照「網站的零件」編號，講義是照「做的順序」分章）：

| 架構圖 | 講義章節 | 筆記在哪 |
| --- | --- | --- |
| ① 專案與預算 | 第 1 章 建立專案 | [[AWS/01 企業新事業部上雲 從專案到 VPC\|單元 1～5]] |
| ② 團隊成員 | 第 2 章 邀請團隊成員 | 同上 |
| ③ GitHub、④ Codespaces | 第 3 章 教材同步 | 同上 |
| ⑤ S3 | 第 4 章 資料上雲 | 同上 |
| ⑥ VPC | 第 5 章 網路規劃 | 同上 |
| ⑦ EC2 | 第 6 章 部署到虛擬機 | [[AWS/02 企業新事業部上雲 部署 EC2 到監控與收尾\|單元 6～10]] |
| ⑧ CloudWatch＋健康檢查 | 第 7 章 資源監控（警報＋金絲雀） | 同上 |
| ⑨ Log | 第 8 章 程式 Log 監控 | 同上 |
| ⑩ CloudTrail | 第 9 章 稽核與事件調查 | 同上 |
| （拆掉整張圖） | 第 10 章 收尾 | 同上 |

## 白板全貌：一個 AWS 帳號裡有什麼

老師用一張圖把今天所有服務放回「一個 AWS 帳號」裡。下面是照白板重畫的版本（字跡看不清的地方標了 ?）。

![[AWS/images/aws-account-overview.svg|白板全貌：一個 AWS 帳號裡有什麼]]

### 這張圖怎麼看：五條線

**① 帳號外框：先管錢（單元 1）**
最大的藍框是 **AWS Account**。左上角掛著 **預算** 和 **專案 tag**：開任何東西前先設預算提醒，每個資源都貼上 `Project = course-site`，帳單才分得出是哪個專案花的。

**② 中間兩台 EC2：正式 vs 測試（單元 6）**
左邊那台是**正式環境**，**外人（訪客）** 從外面連進來看網站；右邊那台是**測試環境**，只給自己人試新版本，外人連不到。新東西先在測試機驗過，再上正式機，壞了也不會影響客人。
（今天實作只開了一台，就是左邊那台正式機。）

**③ IAM Role：機器的權限（單元 6）**
兩台 EC2 中間的圓圈是 **IAM Role（權限）**。機器要去讀 S3 桶子裡的 **Data**（今天是課程照片），不是把帳號密碼寫進程式，而是**掛一張角色**，角色只給 S3 唯讀。藍色長箭頭就是「EC2 透過角色去拿 S3 的資料」。

**④ 下面兩條線：誰可以動這個帳號**
- **部署**（黑線）：**軟體** 寫好後，透過部署把它送進兩台 EC2。今天的做法是 User Data 開機時自動 `git clone`＋`docker run`；公司裡通常會用 CI／CD 自動部署（就像 [[DevSecOps/10 GitHub Actions 自動推送 Docker 映像檔|GitHub Actions 那篇]]）。
- **IAM user**（紅色小人）：每個工程師一個身分，**各自只給需要的權限**（單元 2 邀請成員就是這件事：成員不能動帳單和團隊設定）。

**⑤ 右邊兩個「看」的工具（單元 7、8、9）**
- **CloudWatch** 分兩路：
  - **硬體** → 指標（?）：CPU、狀態檢查、記憶體這些數字，超過門檻就發警報（單元 7）。
  - **軟體** → 日誌 → **filter**：程式的紀錄送上來，用篩選條件挑出錯誤（例如 status ≥ 400），變成數字再設警報（單元 8）。
  - 最後都可以放到 **Dashboard** 一頁看全部（今天實作沒有做 Dashboard）。
- **CloudTrail：所有操作都記錄**。誰在什麼時候改了什麼設定都查得到，單元 9 就是靠它抓到是誰刪了安全群組的 80 規則。

### 白板元素對照到今天的單元

| 白板上的東西 | 是什麼 | 今天哪個單元做的 |
| --- | --- | --- |
| 預算、專案 tag | 先管錢、分帳 | 單元 1 |
| IAM user＋權限 | 人的身分，各給各的權限 | 單元 2 |
| Data／桶子 | S3 放資料 | 單元 4 |
| EC2（正式、測試） | 跑網站的機器 | 單元 6（只做正式那台） |
| IAM Role（權限） | 機器的身分，用來讀 S3 | 單元 6 |
| 部署 ← 軟體 | 把程式送上機器 | 單元 3（打包）、單元 6（User Data） |
| CloudWatch 硬體 | 指標＋警報 | 單元 7 |
| CloudWatch 軟體 → filter | 日誌＋指標篩選條件 | 單元 8 |
| Dashboard | 把圖表集中一頁 | 今天沒做 |
| CloudTrail | 所有操作都記錄 | 單元 9 |

> 一句話記：**帳號先設預算 → 人用 IAM user、機器用 IAM Role → 軟體部署到 EC2 → CloudWatch 看機器和程式 → CloudTrail 看人做了什麼。**

### 白板看不清楚的地方

- CloudWatch「硬件 →」後面那個字看不清，照上下文寫成「指標」（?）。
- 左邊 EC2 外框下方的黑字看不清，照「外人連進來」和右邊寫「測試」，判斷是正式（生產）環境（?）。
- 綠色桶子旁的直寫字看不清，照圖形和 Data 的連線判斷是 S3 資料桶（?）。

## 今天的整體架構（AWS 名詞版）

```mermaid
flowchart TB
  U["訪客"] --> IGW["IGW 網際網路閘道"]
  subgraph VPC["VPC：自己的網路大樓"]
    RT["路由表：0.0.0.0/0 → IGW"]
    subgraph PUB["公有子網路"]
      SG["安全群組（房門口保全）"]
      EC2["EC2：跑網站的虛擬機"]
    end
  end
  IGW --> RT --> SG --> EC2
  EC2 -- "IAM 角色" --> S3["S3：放照片的桶子"]
  EC2 --> CW["CloudWatch：指標、日誌、警示"]
  CT["CloudTrail：誰改了什麼"] -.-> VPC
```

先看中間「訪客 → IGW → 路由表 → 安全群組 → EC2」，這條通了網站才打得開。右邊是 EC2 的幫手，虛線是出事後拿來查人的。

---

## 一、S3：放檔案的桶子

S3 只有兩個角色：**Bucket（儲存貯體）** 是桶子，**Object（物件）** 是丟進去的檔案。

```mermaid
mindmap
  root((S3))
    Bucket 桶子：放哪裡、怎麼保護
      區域 Region
      名稱全球唯一
      封鎖公開存取
      版本控制
    Object 物件：多大、多常用、誰能看
      大小上限
      儲存類別
      存取權限
```

### 儲存類別怎麼選

口訣：**越少拿，放著越便宜，拿出來越貴。**

```mermaid
flowchart LR
  A["常常拿<br/>Standard"] --> B["約一個月一次<br/>Standard-IA"]
  B --> C["約一季一次<br/>Glacier Instant"]
  C --> D["約一年一次、可以等<br/>Glacier Flexible"]
  D --> E["幾乎不拿、等數小時<br/>Glacier Deep Archive"]
  A -. "存放費 ↓、取出費 ↑" .-> E
```

| 類別 | 適合什麼 | 放在幾個 AZ | 最短計費天數 | 取出另外收費 |
| --- | --- | --- | --- | --- |
| Standard | 常用的檔案 | 3 個以上 | 無 | 否 |
| Standard-IA | 約一個月拿一次 | 3 個以上 | 30 天 | 是 |
| One Zone-IA | 不常用、壞了能重做 | **1 個** | 30 天 | 是 |
| Intelligent-Tiering | 猜不到多常用 | 3 個以上 | 無 | 否，但收監控費 |
| Glacier Instant Retrieval | 約一季拿一次，要立刻讀 | 3 個以上 | 90 天 | 是 |
| Glacier Flexible Retrieval | 約一年一次，可以等 | 3 個以上 | 90 天 | 是 |
| Glacier Deep Archive | 幾乎不拿，等數小時 | 3 個以上 | 180 天 | 是 |

- **IA** = Infrequent Access（不常存取）。另外還有 **Express One Zone**，給要極低延遲的程式用。
- **One Zone 的風險**：只放一個 AZ，那個機房出事資料可能就沒了，不能重做的資料別放這。

### 白板和現行規定不同的地方

- **單一物件上限**：白板寫 5 TB，AWS 在 2025 年 12 月已提高到 **50 TB**（考古題可能還是寫 5 TB）。
- **單次上傳 5 GB**：是 CLI／SDK 一次 PUT 的上限，更大要用分段上傳；用主控台網頁上傳，單檔上限 160 GB。
- **Snow Family**（寄硬體搬資料）：現在不開放新客戶，AWS 建議改用 DataSync（走網路）或 Data Transfer Terminal（帶硬碟去現場傳）。

---

## 二、VPC：你自己的網路大樓

老師的比喻：**進 EC2 就像訪客進大樓找一間房**，請求要一關一關走，任何一關沒過就連不上。這條順序背起來，排錯時照著查。

```mermaid
flowchart LR
  V["訪客"] --> G["大門<br/>IGW"]
  G --> R["樓層指引<br/>路由表"]
  R --> F["樓層門禁<br/>NACL（子網路）"]
  F --> D["房門口保全<br/>安全群組（機器）"]
  D --> H["房間<br/>EC2 上的程式（port 80）"]
```

### 公有與私有子網路

子網路名稱叫 public 沒有用，**看的是它的路由表**。

```mermaid
flowchart TB
  IGW["IGW"]
  subgraph VPC["VPC 10.0.0.0/16"]
    RP["公有路由表<br/>local ＋ 0.0.0.0/0 → IGW"] --- P1["public1"] & P2["public2"]
    RV["私有路由表<br/>只有 local"] --- V1["private1"] & V2["private2"]
  end
  IGW <--> RP
```

EC2 要讓外面連得到，**三個條件缺一不可**：

1. 子網路的路由表有 `0.0.0.0/0 → IGW`。
2. 機器有公有 IP。
3. 安全群組放行那個連接埠（例如 HTTP 80）。

### NACL 和 Security Group

| 比較 | NACL | Security Group |
| --- | --- | --- |
| 保護範圍 | 整個子網路 | 單一機器（網卡） |
| 規則 | 可以允許，也可以拒絕 | 只能寫允許 |
| 回程流量 | 要自己開（stateless） | 自動放行（stateful） |
| 比對方式 | 照編號由小到大，中了就停 | 全部規則一起看 |
| 大樓比喻 | 樓層門禁 | 房門口保全 |

用 Cisco 來記：NACL 很像路由器上的 ACL，按編號由小到大比對、中了就停。

```mermaid
sequenceDiagram
  participant C as 訪客
  participant N as NACL（無狀態）
  participant S as 安全群組（有狀態）
  participant E as EC2
  C->>N: 請求 → 80
  N->>S: 傳入規則有開 80 ✅
  S->>E: 傳入有開 80 ✅
  E-->>S: 回應
  S-->>N: 回程自動放行 ✅
  N-->>C: 傳出規則也要自己開 ⚠️（臨時連接埠）
```

### VPC 怎麼跟外面連：先問要去哪裡，再選門

```mermaid
flowchart LR
  subgraph VPC["我的 VPC"]
    PRI["私有子網路的機器"]
    NAT["NAT Gateway<br/>（放在公有子網路）"]
  end
  PRI -- "上網更新套件<br/>只出不進" --> NAT --> NET(("網際網路"))
  PRI -- "不經網路連 S3" --> EP["VPC Endpoint"] --> S3["S3 等 AWS 服務"]
  VPC <-- "VPC Peering<br/>兩棟大樓接天橋" --> V2["廠商的 VPC"]
  ORG["組織的共享 VPC"] -. "VPC Sharing<br/>分樓層給別的帳號用" .-> VPC
  VPC -. "Flow Logs<br/>進出登記簿" .-> LOG["紀錄：來源、目的、連接埠、<br/>ACCEPT／REJECT"]
```

| 需求 | 用什麼 | 一句話記法 |
| --- | --- | --- |
| 私有機器要上網更新套件 | NAT Gateway | 只出不進，像公司 NAT |
| 不經網際網路連 S3 | VPC Endpoint | AWS 內網的專用門 |
| 和廠商的 VPC 互通 | VPC Peering | 兩棟大樓接一條天橋 |
| 組織內多個帳號共用網路 | VPC Sharing | 同一棟大樓分樓層給別人用 |
| 查流量有沒有被擋 | VPC Flow Logs | 大樓的進出登記簿 |

- **NAT Gateway 放在公有子網路**，給私有子網路用；按時間加流量收費，所以今天實作選「無」。
- **Peering 不會轉接**：A 連 B、B 連 C，A 還是連不到 C。兩邊網段也不能重疊。
- **Flow Logs 不記內容**，只記來源、目的、連接埠，以及 ACCEPT 或 REJECT。

---

## 三、EC2：一台虛擬機的零件

在 VMware 建過虛擬機，EC2 是同一件事，只是零件換了名字。

```mermaid
flowchart LR
  subgraph EC2["EC2 執行個體"]
    AMI["AMI<br/>＝安裝映像檔／範本"]
    TYPE["執行個體類型<br/>＝CPU、記憶體規格"]
    ENI["網路介面＋安全群組<br/>＝虛擬網卡＋防火牆"]
    EBS["EBS<br/>＝虛擬硬碟"]
    UD["User Data<br/>＝開機腳本"]
    TAG["Tag<br/>＝標籤／備註"]
  end
```

開一台 EC2 的順序：挑 **AMI** → 選**規格** → 選**網路和防火牆** → 選**硬碟** → 貼 **User Data** → 加 **Tag** → 啟動。

### 怎麼租：三種計費方式

| 方式 | 像什麼 | 適合 |
| --- | --- | --- |
| On-Demand | 飯店單日房，用多久付多久 | 練習、短期、不確定用量 |
| Reservation（預留） | 簽一年或三年租約換折扣 | 長期一直開著的主機 |
| Spot | 撿便宜空房，房東要用就得搬走 | 被中斷也沒關係的工作 |

### 規格怎麼看

`t3.micro` 拆開看：**t** 是家族（省錢的通用型），**3** 是第幾代，**micro** 是大小。白板的例子是 t2：1 顆 CPU 配 1 GB 是 micro、配 2 GB 是 small；今天實作的 t3.micro 是 2 顆 vCPU、1 GiB。

### 網卡與 IP

```mermaid
stateDiagram-v2
  state "執行中<br/>臨時公有 IP：A" as R1
  state "已停止" as S
  state "執行中<br/>臨時公有 IP：B（換了！）" as R2
  state "已終止（救不回來）" as T
  R1 --> R1: 重新開機（reboot）IP 不變
  R1 --> S: 停止
  S --> R2: 再啟動
  R1 --> T: 終止
```

- **單張網卡**：一般主機。**多張網卡**：一張對外、一張對內，用在 DMZ。
- **臨時公有 IP**：停止再啟動就會換，網站會找不到；reboot 不會變。
- **彈性 IP（Elastic IP）**：固定不變，適合網站。不用時要釋放，放著也會收費。
- 外部 IP 會對應到機器的**內部 IP**，機器裡打 `ip a` 只看得到內部 IP。

### 硬碟：EBS 和 Instance Store

| 比較 | EBS | Instance Store |
| --- | --- | --- |
| 像什麼 | 外接的網路硬碟 | 機器裡的暫存硬碟 |
| 重新開機 | 資料還在 | 資料還在 |
| 停止（關機） | 資料還在 | **資料消失** |
| 終止 | 看「終止時刪除」有沒有勾 | 資料消失 |
| 適合 | 系統碟、資料庫 | 快取、暫存 |

選 EBS 種類時看兩件事：**空間**要多大、**效能**要多快。備份靠快照（Snapshot）。

### User Data 和 Metadata

```mermaid
flowchart LR
  YOU["你"] -- "User Data<br/>開機待辦清單（第一次開機執行）" --> EC2["EC2"]
  EC2 -- "問：我是誰？" --> MD["Metadata<br/>169.254.169.254<br/>（只有機器自己連得到）"]
  MD -- "IP、執行個體 ID、<br/>IAM 角色的臨時憑證" --> EC2
```

### Tag 的兩個用途

- **帳務**：成本分配標籤，看每個專案花多少。今天都加 `Project = course-site`。
- **權限**：例如規定只能操作某個標籤的機器。

### 怎麼連進主機

```mermaid
flowchart TB
  subgraph A["方法一：SSH 直連"]
    PC1["你的電腦＋Key pair 私鑰"] -- "port 22" --> SG1["安全群組要放行<br/>你的 IP"] --> E1["EC2"]
  end
  subgraph B["方法二：EC2 Instance Connect（今天用的）"]
    PC2["瀏覽器"] --> IC["AWS Instance Connect 服務"] -- "port 22" --> SG2["安全群組只放行<br/>instance-connect 前綴清單"] --> E2["EC2"]
  end
```

**前綴清單（Prefix list）** 是一組由 AWS 維護的 IP 網段名單。SSH 規則選它，等於只讓 Instance Connect 進來，不用對全世界開 22。白板還寫了 **VPN**：先連進公司網路，再從公司的 IP 或內網連主機，安全群組就只要放行公司。

---

## 四、監控與排錯

### 先看錯誤訊息，就知道查哪裡

```mermaid
flowchart TB
  E["瀏覽器打不開網站"] --> Q{"錯誤訊息是？"}
  Q -- "DNS_PROBE…" --> D["名稱找不到 IP<br/>查 DNS、hosts 檔、網址拼字"]
  Q -- "CONNECTION_REFUSED" --> R["到了主機，但沒程式在聽<br/>查 Docker 有沒有跑、連接埠對不對"]
  Q -- "CONNECTION_TIMED_OUT" --> T["封包半路不見<br/>查路由表、公有 IP、安全群組、NACL"]
```

今天第一台 EC2 就是**逾時**：它開在 private1，路由表沒有通往 IGW 的路。所以改 hosts 檔沒有用，重開在 public1 就好了。

### 四個監控工具各看什麼

| 工具 | 回答的問題 |
| --- | --- |
| CloudWatch 指標 | 機器忙不忙？CPU、記憶體 |
| CloudWatch Logs | 程式發生什麼事？誰連進來、404 幾次 |
| Synthetics 金絲雀 | 訪客現在打得開嗎？ |
| CloudTrail | 誰在什麼時候改了什麼設定？ |

單元 9 的事故就是靠這四個一路追：金絲雀說打不開 → 指標說機器沒壞 → Logs 說請求沒進來 → CloudTrail 找到 `RevokeSecurityGroupIngress`（有人刪了 HTTP 80 規則）。

---

## 容易混淆的觀念

| 這兩個 | 差在哪裡 |
| --- | --- |
| IGW ／ NAT Gateway | IGW 可進可出；NAT 只讓裡面的出去 |
| Security Group ／ NACL | 管單一機器、自動放行回程；管整個子網路、回程要自己開 |
| 公有 IP ／ 彈性 IP | 停止再啟動會變；固定不變 |
| 停止 ／ 終止 | 關機，還能再開；整台刪掉，救不回來 |
| EBS ／ Instance Store | 停止後資料還在；停止後資料消失 |
| User Data ／ Metadata | 你交代機器做的事；機器查自己的資料 |
| Peering ／ Endpoint | VPC 連 VPC；VPC 連 AWS 服務 |
| Key pair ／ IAM 角色 | 人登入主機；主機去用 AWS 服務 |
| CloudWatch ／ CloudTrail | 看機器和程式的狀況；看人做了什麼操作 |
| CloudTrail 事件歷史 ／ 線索 | 本來就有，直接查；另外存到 S3，會占空間 |

---

## 選擇題驗收

先自己選，再點開看答案。

**1. 子網路是不是「公有」，看什麼？**
A. 名稱有 public　B. 路由表有 `0.0.0.0/0 → IGW`　C. 機器有公有 IP　D. 安全群組開 80

> [!success]- 答案
> B。名稱只是給人看的，路由表才決定走不走得出去。

**2. 瀏覽器顯示 CONNECTION_TIMED_OUT，最先查什麼？**
A. nginx 設定檔　B. hosts 檔　C. 路由表和安全群組　D. 網頁程式碼

> [!success]- 答案
> C。逾時代表封包半路不見，還沒到程式。

**3. 私有子網路的主機要下載更新，又不能讓外面連進來，用什麼？**
A. IGW　B. NAT Gateway　C. VPC Peering　D. 彈性 IP

> [!success]- 答案
> B。NAT Gateway 只出不進。

**4. 半年才看一次、弄丟也能重做的縮圖，要立刻打得開，哪個最省？**
A. Standard　B. One Zone-IA　C. Glacier Deep Archive　D. Standard-IA

> [!success]- 答案
> B。只放一個 AZ 所以比 Standard-IA 便宜，也能立刻讀取。Deep Archive 要等好幾個小時。

**5. 哪個動作會讓 Instance Store 的資料消失？**
A. 重新開機　B. 停止　C. 改 Tag　D. 登出 SSH

> [!success]- 答案
> B。重新開機資料還在，停止就沒了。

**6. EC2 要讀 S3 的照片，最好的做法是？**
A. 把桶子公開　B. 把存取金鑰寫進腳本　C. 掛 IAM 角色　D. 用 Key pair

> [!success]- 答案
> C。角色給臨時憑證，不用存金鑰，桶子也不用公開。

**7. 要查是誰刪了防火牆規則，看哪裡？**
A. CloudWatch 指標　B. nginx 紀錄　C. VPC Flow Logs　D. CloudTrail

> [!success]- 答案
> D。CloudTrail 記錄人的操作，其他三個記錄機器、程式和流量。

**8. NACL 只開了傳入 80，沒開傳出，網站會怎樣？**
A. 正常　B. 連不上　C. 只有照片壞掉　D. 變慢

> [!success]- 答案
> B。NACL 不會自動放行回程，回應出不去。

---

## 白板看不清楚、待核對

- S3 標題「AWS 6 種（?）存儲」：官方現在列的類別比 6 種多，老師可能是照舊版講。
- VPC 流程裡大樓後面那一格看不清，照位置對應路由表，寫成「樓層指引」（?）。
- VPC 互連右上那個 VPC 的名稱（?），照箭頭看是組織內共享出去的 VPC。

## 參考資料

- [S3 儲存類別](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)
- [S3 上傳大小限制](https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html)
- [Snowball Edge 停止開放新客戶](https://docs.aws.amazon.com/snowball/latest/developer-guide/snowball-edge-availability-change.html)
- [Instance Store 資料保留](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-store-lifetime.html)
- [安全群組與 NACL 比較](https://docs.aws.amazon.com/vpc/latest/userguide/infrastructure-security.html)

## 相關

- [[AWS/01 企業新事業部上雲 從專案到 VPC|單元 1～5：專案、團隊、S3、VPC]]
- [[AWS/02 企業新事業部上雲 部署 EC2 到監控與收尾|單元 6～10：EC2、監控、事件調查、收尾]]
- [[資安網路技術/06 ACL 存取控制清單|Cisco ACL]]（對照 NACL）
- [[VMware/01 虛擬化與 vSphere 概論|虛擬化概論]]（對照 EC2）
- [[主題/AWS|AWS 雲端主題頁]]
