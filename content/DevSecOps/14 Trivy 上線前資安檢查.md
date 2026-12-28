---
title: Trivy 上線前資安檢查：三層掃描，把漏洞修到零
date: 2026-12-28
tags:
  - DevSecOps
  - Docker
  - Trivy
  - 資安
  - 網工班
draft: false
---

> 情境：公司部落格 `cxcxc-web` 準備上線，資安規定要先交一份掃描結果，修得了的嚴重問題都要先處理。這次用 **Trivy** 從系統、專案、封裝三層各掃一次，邊掃邊修，最後把三份乾淨的報告推上 GitHub。

我的實作：[s1aytrue77/cxcxc-security-lab](https://github.com/s1aytrue77/cxcxc-security-lab)（2026-12-28，在 Codespaces 完成）

## 先看結果

這是我最後推上 repo 的三份報告：

| 層 | 指令 | 報告 | 結果 |
| --- | --- | --- | --- |
| 系統層 | `trivy image cxcxc-web` | `reports/image.txt` | alpine 3.24.4，漏洞 **0** |
| 軟體專案層 | `trivy fs .` | `reports/fs.txt` | `package-lock.json` 漏洞 **0**，沒有掃到機密 |
| 封裝層 | `trivy config web/` | `reports/config.txt` | Dockerfile 設定問題 **0**（有一條列入例外，見下方） |

> 報告裡 `0` 和 `-` 不一樣：`0` 是掃過、沒問題；`-` 是這一項沒有掃。

## 為什麼要掃三層

```mermaid
flowchart TB
  subgraph REPO["專案資料夾"]
    SRC["文章、package-lock.json、.env"]
    DF["web/Dockerfile"]
  end
  REPO -->|"docker compose build"| IMG["映像檔 cxcxc-web<br/>Alpine ＋ nginx ＋ 建好的網頁"]
  SRC -.->|"trivy fs ."| R2["軟體專案層<br/>相依套件漏洞、誤放的金鑰"]
  DF -.->|"trivy config web/"| R3["封裝層<br/>Dockerfile 寫法不安全"]
  IMG -.->|"trivy image"| R1["系統層<br/>作業系統套件漏洞"]
```

三層各看各的，不能互相取代。最好的例子是 `.env`：Dockerfile 用多階段建置，最後的映像檔只帶走建好的網頁，所以 `trivy image` 看不到 `.env`，要靠 `trivy fs` 才抓得到。

Trivy 只檢查**上線前的靜態內容**。容器跑起來以後，有人進去下指令或程式連到奇怪的位址，不在它的範圍。

## 課堂白板：把整件事串起來

依 12/28 課堂白板重畫。實線是老師講的檢查路線，虛線是課堂上留下來的延伸問題。

```mermaid
flowchart LR
  T["Trivy<br/>靜態掃描"] --> P["源碼的套件庫"]
  T --> D["Dockerfile"]
  T --> DB["漏洞資料庫"] --> AVD["AVD 網站<br/>查漏洞說明"]
  D --> I["底層引用的 Image"] --> L["舊版的底層 Linux"]
  T --> CASE["這次抓到的案例"]
  CASE --> C1["程式碼裡的環境變數<br/>.env 金鑰"]
  CASE --> C2["使用 root 身分"] --> SKIP["暫不檢測<br/>.trivyignore"]
  CASE --> C3["沒有做健檢<br/>HEALTHCHECK"]
  T -.-> Q1["別家的軟體？"]
  T -.-> Q2["有動態掃描嗎？"]
  Q1 -.-> Q3["三大雲有沒有方案？"]
  Q2 -.-> Q3
```

最值得記的是 Dockerfile 那條線：我們只寫了一行 `FROM nginx:1.24-alpine`，卻把**它底下那個舊版 Linux 的漏洞也一起帶進來**。漏洞不在我們寫的程式裡，一樣要負責處理。

## 我改了哪些檔案

| 檔案 | 改了什麼 | 解決哪一層 |
| --- | --- | --- |
| `web/Dockerfile` | 基底從 `nginx:1.24-alpine` 換成 `nginx:1.30.9-alpine` | 系統層 |
| `web/Dockerfile` | 加 `RUN apk upgrade --no-cache` | 系統層 |
| `.env` | 刪除 | 軟體專案層 |
| `.gitignore` | 加一行 `.env` | 軟體專案層 |
| `web/Dockerfile` | 加 `HEALTHCHECK` | 封裝層 |
| `.trivyignore` | 寫入 `DS-0002` 和理由 | 封裝層 |
| `reports/` | 三份掃描報告 | 交付 |

改完的 Dockerfile 第二段：

```dockerfile
FROM nginx:1.30.9-alpine

RUN apk upgrade --no-cache
COPY web/default.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /usr/src/app/public /usr/share/nginx/html

HEALTHCHECK CMD wget -qO- http://127.0.0.1/healthz || exit 1
```

## 準備：安裝指定版本的 Trivy

檢查工具本身也曾被換成惡意版本，所以要自己決定裝哪一版，裝完馬上確認：

```bash
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/v0.77.0/contrib/install.sh | sh -s -- -b /usr/local/bin v0.77.0
trivy --version          # Version: 0.77.0
docker compose build     # 先把要上線的映像檔建出來
```

## 第一層：系統層

### 掃描，先看最嚴重的

```bash
trivy image cxcxc-web
trivy image --severity HIGH,CRITICAL cxcxc-web
```

| 欄位 | 怎麼看 |
| --- | --- |
| Library | 哪個套件有問題 |
| Vulnerability | 漏洞編號（CVE），附說明連結 |
| Severity | 嚴重程度 |
| Installed Version | 現在裝的版本 |
| Fixed Version | 修好的版本；**有值就代表修得了** |

### 從 66 個修到 0 個

```mermaid
flowchart LR
  A["nginx:1.24-alpine<br/>共 66 個<br/>CRITICAL 2、HIGH 11"] -->|"換新的基底"| B["nginx:1.30.9-alpine<br/>共 19 個<br/>CRITICAL 0、HIGH 9"] -->|"apk upgrade"| C["0 個"]
```

> 這是我 12/28 自己掃到的數字：第一次共 66 個，只看 HIGH、CRITICAL 剩 13 個；換基底後剩 19 個；更新套件後歸零。漏洞資料庫每天更新，不同天掃，數字會不一樣。

1. **找來源**：掃描標題是 alpine 3.17.7，表上全是 Alpine 的系統套件，不是我們寫的網站。問題出在 Dockerfile 第二段的 `FROM`，它把舊版 Alpine 一起鎖住了。
2. **換基底**：改成 `nginx:1.30.9-alpine`。寫固定版號，不寫 `nginx:alpine`，每次建置的結果才會一樣。
3. **查依據**：點表格裡的連結看漏洞說明（我查的是 `CVE-2026-124747`，BusyBox 的越界寫入），再到 [Alpine 安全追蹤網站](https://security.alpinelinux.org) 對照修補版本。這樣才能回答「你怎麼確定修好了」。
4. **自己補**：剩下的漏洞 Alpine 已經修好，只是 nginx 官方映像檔還沒重建。不用等，加 `RUN apk upgrade --no-cache` 自己更新。`--no-cache` 是不把套件索引留在映像檔裡，體積比較小。
5. **確認沒改壞**：`docker compose up -d` 後打開 8080 看首頁，再看 `/healthz`，我這裡回傳 `ok`。

每次改完 Dockerfile 都要**先重建再掃**，不然掃到的還是舊的映像檔。

## 第二層：軟體專案層

```bash
trivy fs .
```

套件漏洞是 0，但 `.env` 裡有一組 `STRIPE_SECRET_KEY` 被抓出來，列為 CRITICAL（課程放的假金鑰）。處理方式：

```bash
rm .env
echo ".env" >> .gitignore
trivy fs .               # 再掃一次，確認歸零
```

> [!warning] 掃描歸零，不代表金鑰消失
> `.env` 從最新版本拿掉了，但我的 repo 第一個 commit 裡還看得到它，因為 Git 會保留舊版本，而 `trivy fs` 只看現在的檔案。這次是假金鑰所以沒關係；**如果是真的，要立刻作廢並重新申請**。詳細補救做法在 [[DevSecOps/07 不小心推出敏感檔的補救|不小心推出敏感檔的補救]]。

## 第三層：封裝層

```bash
trivy config web/
```

套件沒有漏洞，不代表 Dockerfile 的寫法就安全。27 項檢查裡有 2 項失敗：

| 規則 | 嚴重度 | 問題 | 處理 |
| --- | --- | --- | --- |
| DS-0026 | LOW | 沒有健康檢查 | 修好 |
| DS-0002 | HIGH | 預設用 root 執行 | 評估後暫緩，留下理由 |

### 修好：加上 HEALTHCHECK

容器在跑，不代表網站有回應。加上健康檢查後，Docker 會定時去問 `/healthz`：

```dockerfile
HEALTHCHECK CMD wget -qO- http://127.0.0.1/healthz || exit 1
```

重建、啟動後看 `docker compose ps`，出現 `(healthy)` 就成功，我的容器有變成 healthy。沒有另外設定間隔時，Docker 預設每 30 秒檢查一次，所以剛啟動要等一下。

### 暫緩：寫進 .trivyignore

要解決 DS-0002，得換成不用 root 的映像檔 `nginx-unprivileged`。但講義實測，換過去反而多出超過百個漏洞，所以先不換，把規則和理由寫進 `.trivyignore`：

```text
# 改用無 root 映像檔（nginx-unprivileged:alpine）漏洞反而超過百個，暫緩切換待上游收斂

DS-0002
```

所以封裝層報告的 0，意思是「一條修好、一條評估後放行」，**root 的問題其實還在**。理由一定要寫，別人才知道這是評估過的，不是漏掉。

## 產出報告並交付

```bash
mkdir -p reports
trivy image  -o reports/image.txt  cxcxc-web
trivy fs     -o reports/fs.txt     .
trivy config -o reports/config.txt web/

git status               # 先看要交出去的是哪些檔案
git add .
git commit -m "chore: fix security issues and add reports"
git push
```

截圖不好核對，報告檔可以留存，也能跟 commit 裡的修改一起看。

## 容易踩的雷

| 看到什麼 | 原因與處理 |
| --- | --- |
| 改了 Dockerfile，漏洞數沒變 | 還沒 `docker compose build` |
| 健康狀態一直卡在 `starting` | 網址寫了 `localhost`，在這個環境會先走 IPv6 連不上，改成 `127.0.0.1` |
| 加了 `-o`，螢幕上什麼都沒有 | 正常，結果在 `reports/` 裡 |
| 第一次掃很久 | 正在下載漏洞資料庫 |

## 延伸：白板上的三個問題

這一段是課後查官方文件整理的，課堂上沒有實作。

**有別家的軟體嗎？** 有。同樣是掃映像檔的開源工具還有 Grype 和 Clair。

**有動態掃描嗎？** Trivy 這次做的都是靜態掃描，也就是東西還沒跑就先檢查。容器跑起來後，要換另一類工具盯著它的行為，例如開源的 Falco。

| | 靜態掃描 | 執行期監控（動態） |
| --- | --- | --- |
| 什麼時候 | 上線前 | 容器跑起來之後 |
| 看什麼 | 套件版本、設定、金鑰 | 正在發生的行為，例如可疑的程式或連線 |
| 像什麼 | 出門前檢查門窗 | 家裡的監視器 |
| 工具 | Trivy、Grype、Clair | Falco |

**三大雲有沒有方案？** 都有，而且兩種都有：

| 雲 | 掃映像檔 | 執行期監控 |
| --- | --- | --- |
| AWS | [Amazon Inspector](https://docs.aws.amazon.com/inspector/latest/user/scanning-ecr.html)（掃 ECR） | [GuardDuty Runtime Monitoring](https://docs.aws.amazon.com/guardduty/latest/ug/runtime-monitoring.html) |
| Google Cloud | [Artifact Analysis](https://docs.cloud.google.com/artifact-analysis/docs/vulnerability-scanning)（掃 Artifact Registry） | [Container Threat Detection](https://docs.cloud.google.com/security-command-center/docs/concepts-container-threat-detection-overview) |
| Azure | [Defender for Containers](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-containers-introduction)（掃 ACR 等） | 同樣是 Defender for Containers |

雲端方案還有一個好處：映像檔推上去之後，有新漏洞公布時可以再重新比對。Trivy 是我們下指令才掃，所以上線後也要記得定期再掃。

## 一句話

掃映像檔（換基底＋更新套件）→ 掃專案（移走金鑰）→ 掃 Dockerfile（補健康檢查，不修的寫理由）→ 三份報告跟著程式一起交出去。

## 相關

- [[DevSecOps/07 不小心推出敏感檔的補救|不小心推出敏感檔的補救]]：金鑰進了 Git 歷史怎麼辦
- [[DevSecOps/12 自己寫 Dockerfile 打造網站服務|自己打造網站服務：Dockerfile 與 compose]]：多階段建置怎麼運作
- [[學習手冊/03 雲端課程複習筆記#5. Trivy 上線前資安檢查|雲端課程複習筆記：Trivy]]：只想查指令看這裡
- [[主題/DevSecOps|DevSecOps 主題頁]]
