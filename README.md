<div align="center">

<img src="assets/header.svg" width="100%" alt="Hi, I'm Ciren" />

**後端工程師 ・ Java / Spring Boot ・ 事件驅動架構 ・ TypeScript 全端**

</div>

---

### 🙋 關於我

- 主力是 **Java 後端**：Spring Boot 微服務、Kafka、CDC（Debezium）、MySQL
- 也會把產品做完整：Vue 3 / Quasar 前端、Cloudflare Workers、PWA 離線優先
- 做過的領域題目：半導體晶圓廠（EAP／SECS-GEM、FDC、R2R、派工、良率分析）、面板產線（MES／FDC／EAP）、金流（LINE Pay、綠界）、身分驗證（OIDC）、物流串接
- 重視工程習慣：型別檢查、自動化測試、CI、把設計決策寫成文件（ADR）
- 用 AI agent（Claude Code、Codex）協作開發，並用 `AGENTS.md` 統一規範，讓產出一致、可 review

### 🚀 代表作品

| 專案 | 在做什麼 | 技術重點 |
| --- | --- | --- |
| [**wafer-fab-demo**](https://github.com/Ciren22007524/wafer-fab-demo) | 一台蝕刻機的 EAP／EES 展示：重播真實的矽深蝕刻感測訊號（BOSCH 公開資料集），FDC 逐片判異常、MES hold、R2R 調整下一片；另保留整廠版（晶圓圖、良率、派工） | C#／.NET（EAP：HSMS、SECS/GEM、SECS Trace、SEMI E87／E90／E40／E94）、Python（FDC、EWMA R2R、WM-811K CNN）、RabbitMQ、330+ 個測試與 CI |
| [**array-line-demo**](https://github.com/Ciren22007524/array-line-demo) | 模擬 TFT Array 產線的異常處理閉環：機台 sensor 事件 → FDC 判異常 → MES 自動 hold → 人工複判 release | Python（FDC／Flask）、Java（MES）、C#／.NET（EAP：HSMS／SECS-GEM、RMS 配方檢查）、MQTT；hold 意圖先持久化、冪等同步、心跳逾時 |
| **auth-service**（私人 repo，面試時可展示） | 自建的集中式登入服務（OpenID Provider），array-line-demo、Logistics-Service 都用它登入 | 標準 OIDC／OAuth 2.0、強制 PKCE、RS256、refresh token 輪替、fail closed、Cloudflare D1 與 PostgreSQL／Redis 雙執行環境、260+ 個測試 |
| [**PaymentKit**](https://github.com/Ciren22007524/PaymentKit) | 台灣小店收款工具包：門市 LINE Pay 掃碼、網路綠界結帳 | Java 17 library＋Spring Boot；同一筆交易最多送出一次、結果不明只查不重送、金額驗證、條件更新的交易狀態機 |
| [**Debezium-Demo**](https://github.com/Ciren22007524/debezium-demo) | 訂單、商品、點數三個微服務，下單後用事件非同步扣庫存、發點數 | Transactional Outbox + Debezium CDC、冪等消費者、Testcontainers 端到端測試（MySQL＋Kafka＋Debezium）、Spring Cloud Gateway |
| [**Logistics-Service**](https://github.com/Ciren22007524/Logistics-Service) | 物流管理平台：對內統一 API，對外串接多家物流商 | Node.js／TypeScript／Fastify、PostgreSQL、Redis（BullMQ）、outbox、綠界超商物流、OIDC 登入 |
| [**RepRoute**](https://github.com/Ciren22007524/reproute) | 健身課表 PWA：依健身房現有器材排課，推薦替代動作 | local-first（IndexedDB 為主、D1 備份）、Hono on Cloudflare Workers、JWT 驗證 fail closed、Vitest、GitHub Actions CI |
| [**jobdeck-tw**](https://github.com/Ciren22007524/jobdeck-tw) | 本機 MCP server，讓 Claude 用同一組工具操作台灣求職平台（104 可用，Cake、Yourator、1111 部分可用）；最後送出一律由本人按 | TypeScript、MCP、瀏覽器自動化、多平台介面（未實作的平台明確回報而不假裝可用） |

### 🧪 其他公開作品

| 專案 | 在做什麼 | 技術重點 |
| --- | --- | --- |
| [**OAuth-Security-Testing-Dashboard**](https://github.com/Ciren22007524/OAuth-Security-Testing-Dashboard) | 在本機測試 OAuth 安全情境，每個結果都附 HTTP 證據 | Node.js 內建模組、23 個防禦情境與 10 個攻擊模擬、JSON／Markdown 報告 |
| [**bill-radar**](https://github.com/Ciren22007524/bill-radar) | 手機優先的個人財務 PWA，從 Gmail 帳單通知整理每月收支 | Node.js、Gmail API、去重與對帳、PDF 帳單明細、備份還原 |
| [**route-planning**](https://github.com/Ciren22007524/route-planning) | 配送路線規劃 CLI：多車、載重上限、硬時間窗 | TypeScript、執行時不依賴第三方套件、2-opt／模擬退火／禁忌搜尋、獨立的計畫驗證 |
| [**rail-transfer-tw**](https://github.com/Ciren22007524/rail-transfer-tw) | 台鐵、高鐵、台北捷運的行程與轉乘規劃，也能從高鐵車次反查最晚到捷運站的時間 | Next.js、React、TDX API（未設定金鑰時使用示範班次） |
| [**FrameGuard**](https://github.com/Ciren22007524/FrameGuard) | 跨平台桌面錄影小工具 | Python、FFmpeg、三平台 CI |

### 🧰 技術棧

**後端**　
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
<img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" />
<img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white" />
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/C%23_.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white" />

**前端與全端**　
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Quasar-1976D2?style=flat-square&logo=quasar&logoColor=white" />
<img src="https://img.shields.io/badge/Hono-E36002?style=flat-square&logo=hono&logoColor=white" />
<img src="https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white" />

**基礎設施與工具**　
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
<img src="https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white" />

### 🌱 正在學習

Rust、Saga 與分散式交易的補償設計

<img src="assets/footer.svg" width="100%" />
