---
title: 課程回顧（12／24）：從 Git 協作到上雲與監控
date: 2026-12-24
tags:
  - AWS
  - CI-CD
  - 監控
  - 網工班
draft: false
---

> 12/24 老師在白板上畫了一張「課程回顧」，用一條線把 DevOps 課和 AWS 課串起來。和 [[AWS/04 課程全貌 從寫程式到 AWS 上線|課程全貌]] 那張比起來，這張更精簡：只留下**主線五步**、**上雲要顧的四件事**和**監控要看的三件事**。下面照白板重畫，每一段都連到寫過的筆記。

## 一句話記

**開發者 → Git 協作 → 自動化建構測試 → 成品儲存 → 部署（GitHub Pages／虛擬機／雲端）→ 監控，整條線都要檢查安全性（DevSecOps）。**

## 白板重畫

![[AWS/images/course-review-1224.svg|課程回顧（12／24）]]

---

## 主線：程式怎麼從開發者走到線上

```mermaid
flowchart LR
  D["開發者"] --> G["Git 協作"] --> B["自動化建構測試<br/>（local）"] --> S["成品儲存"] --> P["部署"]
  P --> GP["GitHub Pages"]
  P --> VM["虛擬機"] --> M["監控"]
  P --> C["雲端（AWS）"]
```

| 步驟 | 在做什麼 | 我實際做過的 | 筆記 |
| --- | --- | --- | --- |
| Git 協作 | 分支、commit、PR，多人一起改同一份程式 | 部落格 PR #1～#7、小組名錄 repo | [[DevSecOps/06 Git branch 與 PR 觀念\|Git branch 與 PR]]、[[DevSecOps/08 自動上線部落格課程總複習\|部落格課程總複習]] |
| 自動化建構測試（local） | 先在自己電腦／Codespaces 把程式 build 起來、跑測試 | `docker build`、`docker run` 先在本機試 | [[DevSecOps/09 Docker 容器應用封裝\|Docker 容器應用封裝]]、[[DevSecOps/12 自己寫 Dockerfile 打造網站服務\|自己寫 Dockerfile]] |
| 成品儲存 | 把做好的成品（映像檔）存起來，部署時直接拿 | GitHub Actions 推映像檔到 Docker Hub | [[DevSecOps/10 GitHub Actions 自動推送 Docker 映像檔\|GitHub Actions 推映像檔]] |
| 部署 → GitHub Pages | 靜態網站直接上 GitHub Pages | 這個部落格（deploy.yml） | [[DevSecOps/08 自動上線部落格課程總複習\|部落格課程總複習]] |
| 部署 → 虛擬機 → 監控 | 服務跑在虛擬機上，再接監控 | Prometheus 監控 nginx | [[DevSecOps/13 Prometheus 服務監控\|Prometheus 服務監控]] |
| 部署 → 雲端 | 跑在 AWS 的 EC2 上 | 課程網站開在 EC2 | [[AWS/02 企業新事業部上雲 部署 EC2 到監控與收尾\|單元 6～10]] |

## 紅線：DevSecOps，整條線都要顧安全

白板上那條紅色弧線從「Git 協作」一路拉到「部署」，旁邊寫著「檢驗過程中的安全性」，下面是 **DevSecOps**。意思是：安全**不是最後才檢查**，而是每一步都要顧到，例如：

- **Git 協作**：密碼、金鑰不能推上 GitHub（推錯了要補救，見 [[DevSecOps/07 不小心推出敏感檔的補救|不小心推出敏感檔的補救]]）。
- **建構測試**：除了檢查功能有沒有壞，也可以加入掃描密碼外洩、套件弱點的工具（見 [[DevSecOps/03 DevSecOps 工具整理|DevSecOps 工具整理]]）。
- **成品儲存**：Docker Hub 的權杖放在 GitHub Secrets，不寫進 yml。
- **部署**：機器用 IAM Role 拿權限，不在腳本裡放存取金鑰。

筆記：[[DevSecOps/01 DevSecOps 架構（一）|DevSecOps 架構]]、[[DevSecOps/02 CICD 流程|CI／CD 流程]]

## 上雲：右邊方框裡要顧的四件事

| 白板上的字 | 意思 | 在 AWS 課做的 | 筆記 |
| --- | --- | --- | --- |
| 伺服器 | 跑程式的機器 | EC2 跑 nginx 容器 | [[AWS/02 企業新事業部上雲 部署 EC2 到監控與收尾\|單元 6]] |
| 網路架構設計 | 機器放在哪個網路、誰連得到 | 自建 VPC、公有／私有子網路、安全群組 | [[AWS/01 企業新事業部上雲 從專案到 VPC\|單元 5]] |
| 資料儲存 | 檔案放哪裡、誰看得到 | S3 放照片、封鎖公開存取 | [[AWS/01 企業新事業部上雲 從專案到 VPC\|單元 4]] |
| 權限操作／雲權限管理 | 人和機器各能做什麼 | IAM user 各自權限、EC2 掛 IAM Role | [[AWS/03 今日觀念總整理 S3 VPC EC2 與監控\|今日觀念總整理]] |

> 白板上外面那個小人（使用者）連進方框裡的伺服器，就是訪客透過網路架構（IGW → 路由表 → 安全群組）連到 EC2。

## 監控：要看的三件事

```mermaid
flowchart TB
  M["監控"] --> HW["軟硬體<br/>機器還活著嗎？服務有在跑嗎？"]
  M --> RES["系統資源消耗<br/>CPU、記憶體、流量"]
  M --> ACT["行為<br/>誰做了什麼操作、有沒有異常請求"]
```

| 要看什麼 | 用什麼 | 筆記 |
| --- | --- | --- |
| 軟硬體狀態 | 狀態檢查警報、金絲雀、Prometheus 的 `nginx_up` | [[AWS/02 企業新事業部上雲 部署 EC2 到監控與收尾\|單元 7]]、[[DevSecOps/13 Prometheus 服務監控\|Prometheus]] |
| 系統資源消耗 | CloudWatch CPU／記憶體指標 | [[AWS/02 企業新事業部上雲 部署 EC2 到監控與收尾\|單元 7、8]] |
| 行為 | CloudWatch Logs（誰連進來、404 幾次）、CloudTrail（誰改了設定） | [[AWS/02 企業新事業部上雲 部署 EC2 到監控與收尾\|單元 8、9]] |

## 自我檢查

1. 主線的五步是什麼？「成品儲存」在我做過的作業裡對應到哪裡？
2. 為什麼「自動化建構測試」要先在 local 做？
3. DevSecOps 的紅線為什麼從 Git 協作拉到部署，而不是只畫在最後？舉兩個例子。
4. 部署可以去哪三個地方？我的部落格是哪一個？
5. 上雲時要顧的四件事是什麼？各對應哪個 AWS 服務？
6. 監控要看哪三件事？「誰刪了安全群組規則」屬於哪一件？

## 相關

- [[AWS/04 課程全貌 從寫程式到 AWS 上線|課程全貌：從寫程式到 AWS 上線]]（12/21 的完整版白板）
- [[主題/AWS|AWS 雲端主題頁]]
- [[主題/DevSecOps|DevSecOps 主題頁]]
