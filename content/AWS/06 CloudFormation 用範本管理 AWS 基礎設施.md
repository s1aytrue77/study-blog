---
title: CloudFormation 入門：用一份範本管理 AWS 基礎設施
date: 2026-12-24
tags:
  - AWS
  - CloudFormation
  - IaC
  - 網工班
draft: false
---

> 前面幾篇的 S3、VPC、EC2 都是在主控台**一個一個點出來**的。這篇改用 **CloudFormation**：把要建的資源寫成一份 YAML 範本，交給 AWS 一次建好、一次改好、一次刪乾淨。這就是 **IaC（Infrastructure as Code，基礎設施即程式碼）**。課程分成 6 個單元加收尾，講義全部在**東京區 ap-northeast-1** 操作（台北區沒有 CloudShell）。

> [!warning] 我的帳號看不到東京怎麼辦
> 新版的「專案」帳號會依聯絡地址固定一個區域，台灣地址固定在**雪梨 ap-southeast-2**，區域選單裡只有雪梨和美國兩區，沒有東京。這門課的範本沒有寫死任何區域（AMI 從 SSM 抓、S3 名稱用帳號 ID），**全部改在雪梨做就好**，結果和講義一樣，只是講義上寫「東京」的地方都換成雪梨。
>
> 切換方法：主控台右上角的區域選單（顯示 Global 或區域名稱的地方）→「亞太地區」→ 選**雪梨 ap-southeast-2**。開 CloudFormation、CloudShell 之前都先看一眼右上角是不是雪梨。

## 一句話記

**範本（Template）是規格書，堆疊（Stack）是照規格書建出來的那一整包資源。** 改東西先看 **Change Set**，上線後用 **Drift** 抓有沒有人偷改，送出前用 **cfn-lint** 抓拼字錯。

## 為什麼不繼續用手點？

| 手動點主控台 | 用 CloudFormation |
|---|---|
| 步驟多，容易漏設一個勾 | 範本寫一次，每次建出來都一樣 |
| 改了什麼、誰改的，很難追 | 範本可以放進 Git，改動有紀錄 |
| 刪除要記得順序，常漏刪還在計費 | 刪除堆疊，裡面的資源一起刪 |
| 換一個區域或帳號要重點一遍 | 同一份範本換地方再部署一次 |

## 全課工作流

課程把「從需求到上線」拆成七站，每一站都有一個工具負責：

![[AWS/images/cfn-workflow.svg|CloudFormation 工作流]]

## 單元與動作對照

| 單元（動作） | 做什麼 | 用的範本 | 看到什麼就算成功 |
|---|---|---|---|
| 一（01～05） | 第一次建堆疊：S3＋VPC | `v1_s3_vpc.yaml` | `CREATE_COMPLETE`、4 筆 Outputs、畫布 10 項資源 |
| 二（06～10） | Change Set 開版本控制，再用 Drift 抓偷改 | `v1_versioning.yaml` | `Modify`、取代 `False`；`DRIFTED` → `IN_SYNC` |
| 三（11） | 讀懂 IAM Role＋EC2 的語法（**不部署**） | `v2_with_role_ec2.yaml` | 看懂 SSM AMI、InstanceProfile、`!GetAtt` |
| 四（12） | CloudShell 跑 cfn-lint | `v2_typo.yaml`、`v2_with_role_ec2.yaml` | 錯的檔出現 2 筆 `E1020`，對的檔**沒有任何輸出** |
| 五（13～14） | 用 Change Set 加上 Role＋EC2 | `v2_with_role_ec2.yaml` | 3 筆 `Add`、7 筆 Outputs、網頁打得開、畫布 13 項 |
| 六（15～16） | IaC 產生器：把手動建的資源反過來變成範本 | （自動產生） | 受管資源反灰、未受管可以勾 |
| 收尾（17） | 照順序清乾淨 | — | 堆疊 (0) |


## 17 個動作速查（對照進度表）

編號和實作進度表一樣，回報時可以直接對照「看到什麼算做到」。

| # | 單元 | 動作 | 看到什麼算做到 |
|---|---|---|---|
| 01 | 一 | 切到東京區（看不到東京就用雪梨），進 CloudFormation | 右上角是 ap-northeast-1（或 ap-southeast-2），左側選單有「堆疊」「Template studio」「IaC 產生器」 |
| 02 | 一 | 看懂 `v1_s3_vpc.yaml` 四塊 | 能用自己的話說出 Parameters、`!Sub`、`!Ref`、Outputs 各做什麼 |
| 03 | 一 | 建立堆疊、上傳範本 | 出現 `course-site-stack`，事件開始有 `CREATE_IN_PROGRESS` |
| 04 | 一 | 看事件與輸出 | `CREATE_COMPLETE`，輸出 4 筆 |
| 05 | 一 | 第一次可視化 | Template studio 畫布 10 項資源 |
| 06 | 二 | 建立變更集 `cs-enable-versioning` | 只有一筆：`Modify`、PhotoBucket、取代 `False` |
| 07 | 二 | 執行變更集 | `UPDATE_COMPLETE`，S3 版本控制已啟用 |
| 08 | 二 | 到 S3 手動暫停版本控制 | S3 屬性頁顯示「已暫停」（故意製造的不一致） |
| 09 | 二 | 偵測漂移 | `DRIFTED`、PhotoBucket `MODIFIED`，預期 Enabled、實際 Suspended |
| 10 | 二 | 改回啟用、再偵測一次 | `IN_SYNC` |
| 11 | 三 | 看懂 `v2_with_role_ec2.yaml` 新增的區塊（不部署） | 能說出 InstanceProfile、SSM AMI、`!GetAtt`、UserData 各解決什麼 |
| 12 | 四 | CloudShell 跑 cfn-lint | 錯的檔出現 `E1020`（第 155 行），對的檔沒有輸出；**兩個都跑過才算** |
| 13 | 五 | 變更集 `cs-add-role-ec2`，勾 IAM 確認 | 3 筆 `Add`，執行後 `UPDATE_COMPLETE` |
| 14 | 五 | 打開驗證網頁、第二次可視化 | 輸出 7 筆、網頁打得開、畫布 13 項 |
| 15 | 六 | 手動建 S3 `legacy-site-demo-…`，貼標籤 | 清單看得到它，標籤 `Project = legacy-site` |
| 16 | 六 | IaC 產生器掃描、篩選、產生範本 | course-site 反灰、legacy-site 可勾，YAML 有 `DeletionPolicy: "Retain"` |
| 17 | 收尾 | 四步清理 | 堆疊清單裡沒有 `course-site-stack`，`legacy-site-demo-…` 也刪掉了 |

> [!tip] 回報進度時要注意
> 把畫面上的狀態**照抄成文字**（例如 `CREATE_COMPLETE`、輸出幾筆、漂移狀態），不要只貼截圖。帳號 ID（S3 名稱後面那 12 碼）、存取金鑰、密碼都不要貼。
> 
> 有些「看起來像錯」的結果是課程故意安排的：動作 09 的 `DRIFTED`、動作 12 的 `E1020`、動作 16 的反灰，都是正確結果。
> 
> 網頁剛部署好可能打不開，等 20～30 秒讓開機腳本跑完再試；網址是 `http://` 不是 `https://`。

---

## 單元一：第一次部署 S3＋VPC

### 範本長什麼樣

一份範本最常用的四段：

| 段落 | 作用 | 生活比喻 |
|---|---|---|
| `Parameters` | 建立時可以填的值，例如專案名稱 | 表單上的空格 |
| `Resources` | 要建的資源（唯一必填的段落） | 購物清單 |
| `Outputs` | 建好後要拿出來看的值，例如 VPC ID | 收據 |
| `AWSTemplateFormatVersion`、`Description` | 版本與說明 | 封面 |

三個最常用的函數：

| 寫法 | 意思 | 例子 |
|---|---|---|
| `!Ref 名字` | 拿參數的值，或拿資源的**主要 ID** | `!Ref AppVPC` → 這個 VPC 的 ID |
| `!Sub "文字${變數}"` | 把變數**填進字串** | `!Sub "${ProjectName}-vpc"` → `course-site-vpc` |
| `!GetAtt 資源.屬性` | 拿資源的**其他屬性**（單元三才用） | `!GetAtt WebInstance.PublicIp` |

我自己寫的縮小版範例，只建一個 S3 加一個 VPC：

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Parameters:
  ProjectName:
    Type: String
    Default: course-site
Resources:
  PhotoBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "${ProjectName}-photos-${AWS::AccountId}"   # 帳號 ID 讓名稱全球唯一
  AppVPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16
Outputs:
  VpcId:
    Value: !Ref AppVPC
```

> [!tip] `${AWS::AccountId}` 是什麼
> 這是 AWS 內建的「虛擬參數」，部署時自動換成你的帳號 ID。S3 名稱要全世界唯一，加上帳號 ID 就不會撞名，也不用把帳號 ID 寫死在範本裡。

### 這次建了哪 10 項資源

![[AWS/images/cfn-architecture.svg|course-site-stack 架構]]

圖裡青色框是單元一建的，紅色框是單元五才加上去的。

VPC、IGW、IGW 掛載、公有子網路、私有子網路、路由表、預設路由、路由表關聯、安全群組，再加上 VPC 外面的 S3，一共 10 項。和 [[AWS/01 企業新事業部上雲 從專案到 VPC|第一篇]]手動點出來的是同一套東西，只是這次一份檔案就建完。

### 操作五步

1. 右上角切到**東京 ap-northeast-1**，搜尋 CloudFormation。
2. 先讀懂範本的 `Parameters`、`!Sub`、`!Ref`、`Outputs`。
3. 「建立堆疊 → 使用新資源（標準）」→ 上傳範本，堆疊名稱填 `course-site-stack`，參數用預設。
4. 看「事件」分頁一列一列建立，大約 1 分鐘變成綠色 `CREATE_COMPLETE`，再到「輸出」看 4 筆 ID。
5. 切到「範本」分頁 →「在範本工作室中開啟」，用 **Template studio** 的畫布確認 10 項資源都連在一起。

> [!note] 名詞對照
> **Template** = 規格書；**Stack** = 照規格書建出來的那一包；**create-stack** = 建立堆疊這個動作；**Outputs** = 建好後拿出來的值；**Template studio** = 把範本畫成架構圖的工具。

---

## 單元二：兩道安全網 Change Set 與 Drift


### Change Set：改之前先預覽

```mermaid
flowchart LR
  A1["改 YAML"] --> A2["建立變更集"] --> A3{"取代？"}
  A3 -- False --> A4["執行<br/>UPDATE_COMPLETE"]
  A3 -- True --> A5["先停下來想清楚"]
```

直接更新堆疊，有些屬性一改 AWS 會**刪掉舊的、建一個新的**（Replacement），資料可能就不見了。Change Set 讓你先看清單再決定要不要執行。

1. 在堆疊上「建立變更集」，上傳 `v1_versioning.yaml`（只多了 S3 的 `VersioningConfiguration: Enabled`），命名 `cs-enable-versioning`。
2. 預覽看到：動作 **Modify**、資源 **PhotoBucket**、取代 **False**，代表原地開啟，不會重建。
3. 按「執行變更集」，約半分鐘 `UPDATE_COMPLETE`。

| 預覽看到的動作 | 意思 |
|---|---|
| `Add` | 新增資源 |
| `Modify` ＋ 取代 `False` | 原地修改，安全 |
| `Modify` ＋ 取代 `True` | **刪掉重建**，要特別小心 |
| `Remove` | 刪除資源 |

### Drift：抓出有人偷改

```mermaid
flowchart LR
  B1["手動改成暫停"] --> B2["偵測漂移"] --> B3["DRIFTED"] --> B4["改回啟用<br/>再測一次"] --> B5["IN_SYNC"]
```

1. 離開 CloudFormation，到 S3 找 `course-site-photos-…` →「屬性」→ 版本控制改成**暫停**。這是在模擬同事沒改範本、直接手動改。
2. 回堆疊按「偵測漂移」，約 15 秒後狀態變 **DRIFTED**，資源標成 **MODIFIED**，詳細頁會列出預期值 `Enabled`、實際值 `Suspended`。
3. 回 S3 改回啟用，再偵測一次，變回 **IN_SYNC**。

> [!warning] Drift 只負責「發現」
> 偵測漂移不會自動幫你改回來。要嘛手動改回去，要嘛把範本改成新的樣子再用 Change Set 更新，讓範本永遠是唯一的真相。

---

## 單元三：擴充 IAM Role＋EC2（只讀語法，不部署）

接下來三個單元是一組：**單元三讀懂 → 單元四用 cfn-lint 檢查 → 單元五才部署**。

新範本在同一個 VPC 裡多了三個資源，從 10 項變 13 項：

```mermaid
flowchart LR
  SSM["SSM 參數<br/>最新 Amazon Linux 2023 AMI"] -- LatestAmiId --> EC2
  Role["AppRole<br/>S3 唯讀權限"] --> IP["AppInstanceProfile<br/>（橋接）"] --> EC2["WebInstance EC2<br/>放在 PublicSubnet"]
  UD["UserData<br/>開機裝 httpd、寫網頁"] --> EC2
  EC2 --> OUT["Outputs 多 3 筆<br/>AppRoleArn、WebPublicIp、WebUrl"]
```

| 新增的段落 | 用到的語法 | 解決什麼問題 |
|---|---|---|
| `LatestAmiId` 參數 | 型別 `AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>` | AMI ID 每個區域都不一樣而且會更新，改從 SSM 抓最新的，不用寫死 |
| `AppRole` ＋ `AppInstanceProfile` | `AWS::IAM::Role`、`AWS::IAM::InstanceProfile` | Role 不能直接掛給 EC2，要透過 InstanceProfile 這個「轉接頭」。EC2 拿到臨時權限，就不用把金鑰寫進機器 |
| `UserData` | `Fn::Base64` ＋ `!Sub` | 開機自動裝 httpd、寫一頁驗證網頁（和 [[AWS/02 企業新事業部上雲 部署 EC2 到監控與收尾|第二篇]]手動貼 User Data 一樣） |
| 新的 Outputs | `!GetAtt AppRole.Arn`、`!GetAtt WebInstance.PublicIp` | `!Ref` 只拿得到主 ID，ARN 和公有 IP 要用 `!GetAtt` |

> [!tip] `!Ref` 和 `!GetAtt` 怎麼選
> 想要「這個東西的 ID」用 `!Ref`。想要它的**其他屬性**（ARN、IP、DNS 名稱）用 `!GetAtt`。`WebUrl` 則是用 `!Sub "http://${WebInstance.PublicIp}"` 把 IP 組成一個可以點的網址。

---

## 單元四：送進 AWS 前先跑 cfn-lint

部署一次要好幾分鐘，打錯一個字要等到失敗才知道很浪費。**cfn-lint** 在本地就把範本檢查一遍。

- 在同一個區域開 **CloudShell**（瀏覽器裡的終端機，講義說已經裝好 cfn-lint）。先打 `cfn-lint --version` 確認；如果顯示找不到指令，再用 `pip install --user cfn-lint` 裝。
- 右上角「動作 → 上傳檔案」，把兩份 YAML 傳上去。

```bash
cfn-lint v2_typo.yaml            # 刻意打錯的版本 → 出現 E1020
cfn-lint v2_with_role_ec2.yaml   # 正確的版本 → 什麼都沒印，直接回到提示符號
```

### 看懂 E1020 錯誤的四個部分

錯誤訊息大概長這樣：`E1020 'PublicSubnt' is not one of ['ProjectName', ..., 'PublicSubnet', ...]`，後面接 `v2_typo.yaml:155:7`。

> [!note] 講義寫兩筆，我實際只跑出一筆
> 講義的截圖有兩筆 E1020（第 109 行和第 155 行）。我用課程範本庫現在的檔案跑，只有第 155 行 `SubnetId: !Ref PublicSubnt` 拼錯，第 109 行是正確的 `PublicSubnet`，所以只出現一筆。檔案應該是後來修過。

| 部分 | 內容 | 告訴你什麼 |
|---|---|---|
| 錯誤代碼 | `E1020` | E 是 Error；`!Ref` 參照到不存在的名字 |
| 寫錯的名字 | `PublicSubnt` | 少打一個 e |
| 合法清單 | `['ProjectName', ..., 'PublicSubnet', ...]` | 範本裡可以參照的名字全列出來，不用自己翻 |
| 位置 | `v2_typo.yaml:155:7` | 第 155 行第 7 欄，改這裡就好 |

> [!success] 沒有輸出就是通過
> cfn-lint 跟很多 Linux 工具一樣，**沒消息就是好消息**。沒有紅字、沒有警告、安靜回到提示符號，就代表檢查過了。

---

## 單元五：用 Change Set 部署 Role＋EC2

1. 回到 `course-site-stack` →「堆疊動作 → 建立變更集」。
2. 選「取代現有範本」，上傳通過檢查的 `v2_with_role_ec2.yaml`，命名 `cs-add-role-ec2`。
3. 參數維持預設（`t3.micro`、SSM 的 AMI），**一定要勾 `CAPABILITY_IAM` 確認框**，不然送不出去。
4. 預覽只有 **3 筆 Add**（AppRole、AppInstanceProfile、WebInstance），原本的 10 項完全不動 → 執行，約 3 分鐘 `UPDATE_COMPLETE`。
5. 「輸出」變 7 筆，點 `WebUrl` 打開驗證網頁；再開 Template studio，畫布變 13 項。

> [!note] 為什麼要勾 CAPABILITY_IAM
> 範本裡有建 IAM 角色，等於「替機器發權限」，屬於敏感操作。AWS 要你明確打勾，表示你知道這份範本會建立權限相關的資源。

驗證網頁上寫了四步提醒，很值得記下來：**先理解業務需求 → 再設計合理的架構 → 與 AI 討論並執行 → 設計測試方案驗證**。範本寫完不是終點。

---

## 單元六：IaC 產生器，接手前輩手動建的資源

情境：前輩以前在主控台手動建了一堆資源，沒有範本。**IaC 產生器**可以掃描帳號，把這些「未受管」的資源反過來產生成範本。

```mermaid
flowchart LR
  A["手動建一個 S3<br/>legacy-site-demo-…<br/>標籤 Project = legacy-site"] --> B["IaC 產生器<br/>掃描特定資源<br/>只勾 AWS::S3::Bucket"]
  B --> C{"用標籤篩選"}
  C -- "course-site<br/>（堆疊建的）" --> D["反灰不能選<br/>由堆疊管理：是"]
  C -- "legacy-site<br/>（手動建的）" --> E["可以勾選<br/>由堆疊管理：否"]
  E --> F["產生範本 legacy-site-iac<br/>帶 DeletionPolicy: Retain"]
  F --> G["交給 AI 整理<br/>→ cfn-lint → Change Set 納管"]
```

| 重點 | 說明 |
|---|---|
| 掃描特定資源 | 全帳號掃描要 10 分鐘以上；只勾 S3 約 1 分鐘 |
| 受管資源反灰 | 已經屬於某個堆疊的資源不能再勾，避免同一個資源被兩份範本管 |
| `DeletionPolicy: Retain` | 產生的範本預設加上「刪堆疊時保留資源」，避免一刪就把舊資源一起刪掉。我產出的範本還多一個 `UpdateReplacePolicy: Retain`：資源被取代時，舊的也保留 |
| 產出的 YAML 很冗長 | 實務上會再整理、跑 cfn-lint、用 Change Set 正式納管 |

---

## 收尾：四步清理順序

```mermaid
flowchart LR
  A["① 刪 IaC 產生器的<br/>範本 legacy-site-iac"] --> B["② 刪手動建的 S3<br/>legacy-site-demo-…"]
  B --> C["③ 清空 course-site-photos<br/>（含所有舊版本）"] --> D["④ 刪除堆疊<br/>確認 堆疊 (0)"]
```

> [!warning] S3 有開版本控制要先清空
> 單元二開了版本控制，桶子裡會有「舊版本」和「刪除標記」。S3 不是空的就刪不掉，堆疊刪除會卡住，所以第 ③ 步要先把所有版本清空，第 ④ 步刪堆疊才會順利。手動建的 S3 不在堆疊裡，要自己刪。

---

## 我的實作紀錄（12／25，雪梨）

17 個動作全部做完。和講義不一樣、或卡住過的地方：

| 單元 | 狀況 | 怎麼解決 |
|---|---|---|
| 全部 | 我的帳號是新版「專案」帳號，區域選單只有雪梨和美國兩區，沒有東京 | 全部改在雪梨 ap-southeast-2 做，結果和講義一樣 |
| 一 | 輸出 4 筆、Template studio 10 項，一次成功 | — |
| 四 | 第一次跑 `cfn-lint v2_typo.yaml` 出現 `E0003 … could not be processed by glob.glob` | 檔案還沒上傳完，cfn-lint 找不到檔案；等上傳完再跑就好 |
| 四 | E1020 只有一筆（第 155 行），講義寫兩筆 | 範本後來修過，一筆是對的 |
| 五 | 打開 Template studio 畫布是空的 | 從左邊選單直接點會開空白範本；要從堆疊的「範本」分頁按「在範本工作室中開啟」 |
| 六 | S3 名稱 `legacy-site-demo-…` 一直說「開頭必須是小寫字母或數字」，資源類型搜尋 `AWS::S3::Bucket` 也找不到 | 從講義複製貼上夾帶隱藏字元，或中文輸入法打成全形；切英文輸入法手打就好 |

> [!tip] 這次學到的小習慣
> 在 AWS 主控台輸入名稱、指令時，**切英文輸入法、用手打**，不要從 PDF 複製。看起來一樣的 `-` 和 `－`，AWS 會當成不同的字。

## 易錯點

- **區域選錯**：整門課要在同一個區域做（講義是東京，看不到東京就用雪梨）。換區域後，前面建的堆疊會「消失」，其實只是在別的區域。台北區沒有 CloudShell，單元四會做不下去。
- **忘了勾 `CAPABILITY_IAM`**：範本有 IAM 資源時不勾就送不出去。
- **在主控台手動改了資源**：堆疊不會自己發現。一般的變更集只比新舊範本，看不到手動改的地方，所以那個改動可能一直留著，也可能在範本改到同一個屬性時被蓋掉。要用偵測漂移才抓得到；要改就改範本。
- **以為 Drift 會自動修好**：它只回報差異。
- **沒看 Change Set 的取代欄位就執行**：`Replacement: True` 代表會重建。
- **刪堆疊失敗**：通常是 S3 還有東西，先清空（含舊版本）。
- **cfn-lint 沒輸出以為壞了**：沒輸出就是通過。
- **從 PDF 複製名稱**：可能夾帶隱藏字元或全形符號，S3 名稱和搜尋框都會報錯。
- **從左邊選單開 Template studio**：開到的是空白範本，要從堆疊的「範本」分頁開。

## 自我檢查

> [!question]- 1. Template 和 Stack 差在哪？
> Template 是 YAML 規格書；Stack 是 AWS 照規格書建出來的那一整包資源。同一份 Template 可以建很多個 Stack。

> [!question]- 2. `!Ref AppVPC` 和 `!GetAtt WebInstance.PublicIp` 各拿到什麼？
> `!Ref` 拿到 VPC 的主要 ID；`!GetAtt` 拿到 EC2 的公有 IP 這個「額外屬性」。

> [!question]- 3. 開 S3 版本控制時，Change Set 預覽應該看到什麼才放心執行？
> 動作 `Modify`、資源 `PhotoBucket`、取代 `False`，代表原地修改、不會重建。

> [!question]- 4. 有人在主控台把版本控制改成暫停，怎麼發現？發現後狀態是什麼？
> 對堆疊執行「偵測漂移」，狀態會是 `DRIFTED`，S3 資源標 `MODIFIED`，看得到預期 `Enabled`、實際 `Suspended`。改回去再測，變 `IN_SYNC`。

> [!question]- 5. 為什麼 IAM Role 要透過 InstanceProfile 才能給 EC2？好處是什麼？
> EC2 只能掛 InstanceProfile，InstanceProfile 再裝著 Role。這樣 EC2 拿到的是會自動輪換的臨時憑證，不用把存取金鑰寫進機器或程式碼。

> [!question]- 6. `cfn-lint` 跑完什麼都沒印，代表什麼？
> 代表靜態檢查通過，沒有錯誤也沒有警告。

> [!question]- 7. IaC 產生器裡，為什麼 course-site 的 S3 是反灰的？
> 它已經由 `course-site-stack` 管理，反灰是為了避免同一個資源被重複納管。

> [!question]- 8. 收尾時為什麼要先清空 course-site-photos 才刪堆疊？
> 桶子開過版本控制，裡面還有舊版本，非空的 S3 刪不掉，堆疊刪除會失敗。

## 相關

- [[AWS/01 企業新事業部上雲 從專案到 VPC|企業新事業部上雲（一）]]：手動建 S3 和 VPC，可以和單元一對照
- [[AWS/02 企業新事業部上雲 部署 EC2 到監控與收尾|企業新事業部上雲（二）]]：手動建 IAM 角色、EC2 與 User Data，可以和單元三、五對照
- [[AWS/05 課程回顧 從 Git 協作到上雲監控|課程回顧（12／24）]]：CloudFormation 屬於「部署 → 上雲」這一段，cfn-lint 也是 DevSecOps「每一步都檢查」的例子
