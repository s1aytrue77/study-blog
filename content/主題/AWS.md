---
title: AWS 雲端
date: 2026-12-14
tags:
  - 主題
  - AWS
---

> 這是「主題頁」，用來把同一個主題的文章串起來。可以請 LLM 依照 `CLAUDE.md` 的規則自動更新。

- **課程**：Amazon AWS
- **上課日期**：12/18 起（依課表推估，可能有誤）

## 相關文章

課程用一個故事串起來：公司的新事業部要把一個課程介紹網站搬上 AWS。

1. [[AWS/01 企業新事業部上雲 從專案到 VPC|企業新事業部上雲（一）：從專案、團隊到 S3 與 VPC]]：專案與預算、邀請成員、Codespaces＋Docker、S3、自建 VPC 與安全群組（單元 1～5）
2. [[AWS/02 企業新事業部上雲 部署 EC2 到監控與收尾|企業新事業部上雲（二）：部署 EC2、監控、事件調查到收尾]]：IAM 角色、User Data、CloudWatch 警報與金絲雀、Log 監控、CloudTrail 調查、清理資源（單元 6～10）
3. [[AWS/03 今日觀念總整理 S3 VPC EC2 與監控|今日觀念總整理：S3、VPC、EC2 與監控（12／21）]]：白板觀念整理、易混淆對照表、選擇題驗收
4. [[AWS/04 課程全貌 從寫程式到 AWS 上線|課程全貌：從寫程式到 AWS 上線]]：DevOps＋AWS 整面白板總整理
5. [[AWS/05 課程回顧 從 Git 協作到上雲監控|課程回顧（12／24）：從 Git 協作到上雲與監控]]：12/24 白板，主線五步、上雲四件事、監控三件事
6. [[AWS/06 CloudFormation 用範本管理 AWS 基礎設施|CloudFormation 入門：用一份範本管理 AWS 基礎設施]]：範本與堆疊、Change Set、Drift、cfn-lint、IAM Role＋EC2、IaC 產生器、清理順序
7. [[AWS/07 Amazon RDS 把資料庫搬上雲|Amazon RDS：把資料庫搬上雲，哪些事可以放手]]：私有子網路與安全群組、Secrets Manager、搬 100 萬筆、IAM 驗證、索引、時間點還原、監控、唯讀複本，附 12/30 板書重畫
8. [[AWS/08 板書整理 從寫程式到上雲|從寫程式到上雲：12／31 板書整理]]：GitHub Actions 到 Docker Hub 的交付流程、Dockerfile 指令、AWS 上的主機與權限、監控，以及 Amplify、AgentCore、Inspector

相關：[[DevSecOps/15 三人協作看板與上線後的稽核|三人協作看板]]，把映像檔跑在 EC2 上，並比較 CloudTrail 和 AWS Config

## 小遊戲

- [[小遊戲/01 資料庫值班員|資料庫值班員]]：12 關學會 Amazon RDS，每關對應到 AWS 07 的一段筆記

## 學習手冊

- [[學習手冊/01 AWS 圖解學習手冊|AWS 圖解學習手冊]]：16 張圖講清楚網路、EC2、S3 與 IAM、監控、CloudFormation 為什麼要這樣設計，附兩次實作對照、刪除順序和排錯地圖
- [[學習手冊/03 雲端課程複習筆記|雲端課程複習筆記]]：第 6～8 份是 AWS 原版、新版專案帳號和 CloudFormation 的操作流程、混淆對照與排錯表

## 待寫

- IAM 使用者、群組與政策（更深入）
- 負載平衡器（ELB）與 Auto Scaling
