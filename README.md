# 🚌 BusTracker

> **即時、開源、可擴充的公車位置查詢系統**

BusTracker 透過 **FastAPI**、**React + Leaflet.js** 與 **Docker Compose** 規劃一站式的公車即時位置查詢服務。專案不僅適合政府或學術單位快速驗證原型，也方便開發者二次開發、客製功能或部署到雲端。

> [!IMPORTANT]
> **Repository status (2026-08-18):** 目前 `main` 主要保存需求、架構、里程碑與 TDX 研究資料；下方 `backend/`、`frontend/`、`collector/`、`docker-compose.yml` 等屬於 **target / planned architecture**，尚未存在於目前 repository tree。歷史脈絡與重啟資訊請見 [`docs/project-archive.md`](docs/project-archive.md)，資料／串流選型的歷史 ADR 請見 [`docs/ADR-0001-data-and-streaming-baseline.md`](docs/ADR-0001-data-and-streaming-baseline.md)。

---

## ✨ 特色功能（目標）

| 類別 | 功能 | 說明 |
|------|------|------|
| 位置查詢 | 公車即時座標 | 以 WebSocket／SSE 持續推送最新經緯度 |
| 路線探索 | 附近站牌 & 路線 | 依照使用者所在位置推薦站牌與可搭乘路線 |
| 到站提醒 | 推播訂閱 | 提前 N 分鐘／公尺通知使用者公車即將到站 |
| 追蹤分析 | 地圖軌跡 | Leaflet 圖層動態描繪移動軌跡；可導出 GeoJSON |

---

## 🏗️ 技術架構（歷史設計基線）

```mermaid
flowchart LR
    subgraph Backend
        A(FastAPI) -->|REST & WebSocket| B[(Redis)]
        A --> C[(PostgreSQL)]
        A --> D[(MongoDB)]
        E((Kafka/RabbitMQ)) --> A
    end
    subgraph Worker
        F(Tracker Collector) --> E
    end
    subgraph Frontend
        G(React + Leaflet.js) -->|SSE/WebSocket| A
    end
```

> - **PostgreSQL**：規劃儲存靜態路線、站牌、行駛規劃。
> - **MongoDB**：規劃寫入時間序列之車輛位置。
> - **Redis**：規劃快取熱點／latest-state 資料。
> - **Kafka**：規劃作為串流解耦與外部定位資料 ingestion。
>
> 以上為 2025 年的 target architecture；重新實作前應依 MVP workload 與 benchmark 重新驗證是否需要全部元件。

---

## 🚀 快速開始

> 目前尚未有可執行的 application scaffold / Docker Compose。下列內容保留為原始開發目標，待實作後更新。

### 1. 先決條件（規劃）

- Docker 20.10+
- Docker Compose v2

### 2. 預期啟動方式

```bash
# Clone
$ git clone https://github.com/Aniels/BusTracker.git
$ cd BusTracker

# 預期：環境變數（待提供 .env.sample）
$ cp .env.sample .env

# 預期：Build & Run（待提供 docker-compose.yml）
$ docker compose up -d --build
```

### 3. 預期測試方式

```bash
# 待 backend/tests 與 Docker Compose 建立後啟用
$ docker compose exec backend pytest -q
```

---

## 📁 目標目錄結構

```text
BusTracker/
├── backend/           # Planned: FastAPI source
│   ├── app/
│   └── tests/
├── collector/         # Planned: transit-data collector
├── frontend/          # Planned: React + Vite + Leaflet.js
├── data/              # Existing: TDX research/sample data
├── docs/              # Existing: SRS, milestones, architecture/archive docs
├── docker-compose.yml # Planned
└── README.md
```

---

## 📚 現有文件

- [`docs/SRS.md`](docs/SRS.md) — 2025-04-19 軟體需求規格基線
- [`docs/milestones.md`](docs/milestones.md) — 12 週開發里程碑規劃
- [`docs/system-architecture.md`](docs/system-architecture.md) — 歷史系統架構摘要
- [`docs/project-archive.md`](docs/project-archive.md) — ChatGPT Project 知識搬遷、設計演進、未完成工作與 restart point
- [`docs/ADR-0001-data-and-streaming-baseline.md`](docs/ADR-0001-data-and-streaming-baseline.md) — PostgreSQL / MongoDB / Redis / Kafka 的歷史選型與 revisit conditions

---

## 📜 授權

本專案採用 **MIT License**，詳見 [LICENSE](LICENSE)。

---

## 🔗 參考資源

- [TDX 運輸資料流通服務](https://tdx.transportdata.tw/)
- [FastAPI](https://fastapi.tiangolo.com/)
- [Leaflet.js](https://leafletjs.com/)
- [Awesome Transit Open Data](https://github.com/Transitland/awesome-transit)
