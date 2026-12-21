---
title: 課程全貌：從寫程式到 AWS 上線（DevOps＋AWS 總整理）
date: 2026-12-21
tags:
  - AWS
  - CI-CD
  - Git
  - 網工班
draft: false
---

> 12/21 老師用一整面白板，把前幾天的 **DevOps 課**（左半邊）和今天的 **AWS 課**（右半邊）串成同一條線：程式從開發者手上出發，經過 Git、GitHub、CI／CD，最後跑在 AWS 上，再用監控盯著。這篇照白板重畫成一張圖，每一站都連到對應的筆記，當作這兩門課的總地圖。

## 一句話記

**寫程式 → Git 管版本 → GitHub 合併 → CI／CD 自動測試部署 → 跑在 AWS → 用監控盯著。**

## 課程全貌圖

照白板重畫（字跡看不清的地方標了 ?）：

![[AWS/images/course-overview.svg|課程全貌：寫程式到 AWS 上線]]

看圖的順序：**從左下的開發者出發，順時針繞一圈**：本機 Git → 推上 GitHub → 自動測試打包 → 部署到 AWS → 上面的監控回頭盯著跑起來的服務。

---

## ① 開發者：DevSecOps 的起點

白板左上角的藍色小人是開發者，旁邊寫了三件事：

| 白板上的字 | 意思 |
| --- | --- |
| 需求設計（?） | 先想清楚要做什麼 |
| 敏感資料保護（?） | 密碼、金鑰不能寫進程式、不能推上 GitHub（DevSecOps 的 Sec） |
| 自動化交付 | 寫好之後，測試、打包、上線都交給機器自動跑 |

筆記：[[DevSecOps/01 DevSecOps 架構（一）|DevSecOps 架構]]、[[DevSecOps/07 不小心推出敏感檔的補救|不小心推出敏感檔的補救]]

## ② Git：在自己電腦管版本

**建立分支 → add → commit**。每做一次 add＋commit，本機就多疊一層版本（白板上紅色一格一格往下疊的方塊），隨時可以回到任何一層。

```mermaid
flowchart LR
  A["改檔案"] -- "git add" --> B["暫存區"] -- "git commit" --> C["新的一層版本"]
  C -. "繼續改" .-> A
```

筆記：[[DevSecOps/04 Git 指令實作紀錄|Git 指令實作紀錄]]、[[DevSecOps/05 Git 發布補充說明|Git 發布補充說明]]

## ③ GitHub 與 PR：雲端的正本

- **推（push）**：把本機的版本送上 GitHub。
- **拉（pull）**：把別人改過的版本拉回來；兩個人改到同一行就會遇到**衝突**，要自己決定留哪一個。
- **分支與 PR**：在分支上做好，開 PR 讓別人審查，再合併回 main（白板下方紅色一排是 main，黑色是分支，綠色是 PR 合回去）。

筆記：[[DevSecOps/06 Git branch 與 PR 觀念|Git branch 與 PR 觀念]]、[[DevSecOps/08 自動上線部落格課程總複習|自動上線部落格課程總複習]]

## ④ CI／CD：測試 → 打包 → 儲存 → 部署

GitHub 收到新版本後，自動跑一條流水線：

```mermaid
flowchart LR
  G["GitHub 收到 push"] --> T["測試<br/>（檢查有沒有壞）"] --> P["打包<br/>（docker build）"] --> S["儲存<br/>（推上 Docker Hub）"] --> D["部署<br/>（送到主機上跑）"]
```

- 我的部落格就是這樣：`deploy.yml` 跑 build → test → deploy，推上 main 就自動更新網站。
- Docker 那門課的 `docker.yml` 是 test → build → push 到 Docker Hub。

筆記：[[DevSecOps/02 CICD 流程|CI／CD 流程]]、[[DevSecOps/10 GitHub Actions 自動推送 Docker 映像檔|GitHub Actions 自動推送 Docker 映像檔]]、[[DevSecOps/12 自己寫 Dockerfile 打造網站服務|自己寫 Dockerfile]]

## ⑤ 部署到 AWS：正式和測試兩台 EC2

白板右半邊就是今天的 AWS 課：**軟體 → 部署 → 測試和正式兩台 EC2**，外人只連得到正式機。帳號外面掛著預算和專案 tag，機器用 IAM Role 讀 S3，人用 IAM user 各自拿權限。

詳細講解：[[AWS/03 今日觀念總整理 S3 VPC EC2 與監控|今日觀念總整理]]（「白板全貌」那一段）、實作在 [[AWS/02 企業新事業部上雲 部署 EC2 到監控與收尾|單元 6～10]]。

> 今天實作是用 EC2 的 User Data 開機時自動 `git clone`＋`docker build`＋`docker run`，等於手動版的部署。把它接到 ④ 的 CI／CD 後面，就是完整的自動上線。

## ⑥ 監控：兩條線一起盯

| 白板位置 | 工具 | 盯什麼 | 筆記 |
| --- | --- | --- | --- |
| 左上（紅） | **Prometheus** → 圖表 | 容器服務的數據，畫成圖、設告警 | [[DevSecOps/13 Prometheus 服務監控\|Prometheus 服務監控]] |
| 右上（紅） | **CloudWatch** → Dashboard | 機器指標、程式日誌、警報 | [[AWS/02 企業新事業部上雲 部署 EC2 到監控與收尾\|單元 7、8]] |
| 右下（黑） | **CloudTrail** | 人做了什麼操作 | [[AWS/02 企業新事業部上雲 部署 EC2 到監控與收尾\|單元 9]] |

Prometheus 和 CloudWatch 做的是同一件事（收數據 → 畫圖 → 告警），差別是 Prometheus 自己架，CloudWatch 是 AWS 幫你架好的。

---

## 對照表：白板每一站在哪篇筆記

| 站 | 做什麼 | 筆記 |
| --- | --- | --- |
| ① 開發者 | 需求、敏感資料保護、自動化交付 | DevSecOps 01、07 |
| ② Git | branch → add → commit | DevSecOps 04、05 |
| ③ GitHub／PR | push、pull、衝突、PR 合併 | DevSecOps 06、08 |
| ④ CI／CD | 測試 → 打包 → 儲存 → 部署 | DevSecOps 02、09～12 |
| ⑤ AWS | 正式／測試 EC2、IAM、S3、預算 | AWS 01～03 |
| ⑥ 監控 | Prometheus、CloudWatch、CloudTrail | DevSecOps 13、AWS 02 |

## 自我檢查

1. 從開發者寫好程式到客人看到網站，中間經過哪幾站？
2. `git add` 和 `git commit` 各做什麼？push 和 pull 的方向是？
3. 為什麼要用分支和 PR，而不是直接改 main？
4. CI／CD 流水線的四個步驟是什麼？我的部落格的 `deploy.yml` 對應哪幾步？
5. 為什麼要分正式和測試兩台機器？外人可以連到哪一台？
6. Prometheus 和 CloudWatch 有什麼相同、什麼不同？CloudTrail 又是看什麼？

## 白板看不清楚的地方

- 開發者旁邊第一行，看起來像「需求設計」（?）。
- 第二行看起來像「敏感資料保護」（?），照 DevSecOps 的脈絡判斷。
- 左下藍色「拉」旁邊的字，看起來像「衝突」（?）。

## 相關

- [[主題/DevSecOps|DevSecOps 主題頁]]
- [[主題/AWS|AWS 雲端主題頁]]
