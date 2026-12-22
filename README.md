<div align="center">

# Tauron

**Crypto market data, price forecasts and an AI assistant in one platform**

![TÜBİTAK 2209-A](https://img.shields.io/badge/T%C3%9CB%C4%B0TAK-2209--A_funded-C8102E?style=flat-square)
![Akdeniz University](https://img.shields.io/badge/Akdeniz_University-Graduation_project-1F4E79?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react&logoColor=white)

<img src="https://skillicons.dev/icons?i=react,ts,tailwind,vite,py,fastapi,postgres,pytorch,sklearn,docker,nginx" alt="React, TypeScript, Tailwind CSS, Vite, Python, FastAPI, PostgreSQL, PyTorch, scikit-learn, Docker, Nginx">

[Features](#features) · [Architecture](#architecture) · [Models](#forecasting-models) · [AI assistant](#ai-assistant) · [Getting started](#getting-started) · [Team](#team)

</div>

---

## Overview

Crypto investors usually follow prices on one site, news on another and blockchain data on a third, then try to connect them by hand. Tauron brings these sources together. It collects market, on-chain and news data, trains forecasting models on it, and presents the results in one interface where users can also ask questions in plain language.

Tauron was built as a computer engineering graduation project at Akdeniz University. It was approved and funded by TÜBİTAK, the Scientific and Technological Research Council of Türkiye, under the **2209-A Research Project Support Programme for Undergraduate Students**.

## Features

<table>
<tr>
<td width="50%" valign="top">

### Market tracking

- Live prices, 24-hour changes and volume from Binance
- Dashboard with interactive charts and a news strip
- Heatmap of the whole market
- Detailed asset pages with price history
- Prices in ten currencies

</td>
<td width="50%" valign="top">

### Price forecasts

- Daily forecasts with confidence intervals
- Trend signal based on the latest market price
- Walk-forward lab: train a model up to a chosen date, then compare its predictions with what happened

</td>
</tr>
<tr>
<td width="50%" valign="top">

### News

- Articles from Bloomberg, CoinDesk, Investing.com, The Block and others
- Duplicate detection
- Short summaries by Gemini with a sentiment score
- Comments on each article

</td>
<td width="50%" valign="top">

### Personal tools

- Named watchlists with undo
- Price alerts on live Binance prices
- In-app notifications
- User accounts with password reset by email

</td>
</tr>
</table>

## Architecture

```mermaid
flowchart LR
    U[Browser] --> G[Nginx gateway]
    G --> F[Frontend<br/>React Router]
    G --> B[Backend<br/>FastAPI]
    G --> A[AI engine<br/>FastAPI]
    F --> B
    B --> A
    B --> D[(PostgreSQL<br/>TimescaleDB)]
    A --> D
    BN[Binance] --> B
    CM[CoinMetrics] --> B
    NS[News sites] --> B
    B -.-> M[Gemini API]
    F -.-> M
```

1. **Collect.** The backend loads price data from Binance and on-chain metrics from CoinMetrics. A background worker runs the news scrapers on a schedule.
2. **Store.** Time series such as prices, metrics and forecasts are kept in TimescaleDB. News embeddings are stored with pgvector when the extension is available.
3. **Learn.** The AI engine builds features from this data, trains the models and writes the forecasts back to the database.
4. **Serve.** The backend exposes everything through a REST API, and the frontend turns it into charts, tables and alerts.

| Service | Folder | Responsibility |
|---|---|---|
| Frontend | `frontend/` | User interface and the assistant's server routes |
| Backend | `backend/` | REST API, authentication, data access and background workers |
| AI engine | `ai_engine/` | Feature building, model training and inference |
| Scrapers | `scrapers/` | News collection, run by the backend |
| Gateway | `docker/` | Nginx, a single entry point for all services |

## Forecasting models

Models are trained separately for each asset, using market prices together with on-chain metrics.

| Model | Description |
|---|---|
| LSTM | Two-layer PyTorch network that reads the last 60 days, with early stopping |
| Ensemble | Weighted combination of Ridge and XGBoost, with one model per forecast day |
| Other models | Gradient boosting, random forest, extra trees, LightGBM and Ridge |

The ensemble uses features that describe both the market and the blockchain, including:

- **On-chain:** net exchange flow, MVRV ratio, NVT ratio, active address growth and average transaction fee
- **Market:** 14-day volatility, 7-day and 30-day momentum, and distance from the 30-day average

To avoid looking into the future, data is split in time order and the LSTM's scaling is fitted on the training window only.

## AI assistant

The assistant is a Gemini chat connected to Tauron's own data through tools. It can:

- look up an asset's price, performance and chart data
- find the biggest gainers, losers and most traded coins
- read the latest curated news, in general or for one asset
- list the user's watchlists
- prepare a watchlist change or a price alert

The last group changes user data, so the assistant only prepares the action. Nothing is saved until the user confirms it in the interface.

## Tech stack

| Area | Technologies |
|---|---|
| Frontend | React 19, React Router 7, TypeScript, Tailwind CSS 4, Recharts, Lightweight Charts |
| Backend | Python, FastAPI, SQLAlchemy (async), Pydantic, JWT |
| Data | PostgreSQL 17, TimescaleDB, pgvector |
| Machine learning | PyTorch, scikit-learn, XGBoost, LightGBM, pandas |
| AI assistant | Gemini, Vercel AI SDK |
| Infrastructure | Docker Compose, Nginx |

## Getting started

### Requirements

- Docker and Docker Compose
- A [Gemini API key](https://aistudio.google.com/) for the assistant and news summaries (optional)

### Run with Docker

```bash
git clone https://github.com/sudeakinci/Tauron_CSE491.git
cd Tauron_CSE491
cp backend/env.example backend/.env   # add GEMINI_API_KEY here
docker compose up --build
```

Then open <http://localhost:8080>.

> [!NOTE]
> The first start can take hours. With an empty database, the backend downloads several years of on-chain data before it becomes available. To skip this, set `AUTO_POPULATE_ONCHAIN_ON_EMPTY_DB: "false"` for the backend in `docker-compose.yml`. The application will start without historical data.

> [!WARNING]
> The passwords and keys in `docker-compose.yml` are for local development only. Change them before deploying anywhere else.

<details>
<summary><b>Run services for development</b></summary>

**Frontend**

```bash
cd frontend
cp .env.example .env
pnpm install
pnpm dev
```

**Backend**

```bash
cd backend
uv sync --extra dev
uv run uvicorn app.main:app --reload
```

The backend needs a running PostgreSQL database, configured in `backend/.env`. API documentation is served at <http://localhost:8000/docs>.

**Tests**

```bash
cd backend
uv run pytest
```

The API test suite covers authentication, assets, watchlists, predictions, news and market data.

</details>

<details>
<summary><b>API overview</b></summary>

All endpoints are under `/api/v1`. Interactive documentation is available at `/docs` on the backend.

| Group | Purpose |
|---|---|
| Auth and users | Registration, login, password reset, profile |
| Assets and market data | Tracked assets, live prices, price history |
| On-chain metrics and indicators | Blockchain metrics and technical indicators |
| Predictions and models | Forecasts, model registry, training and evaluation |
| News | Curated summaries, comments and scraper control |
| Watchlists, alerts, notifications | Personal user data |
| Chat history | Saved assistant conversations |

</details>

## Team

<p align="center">
<a href="https://github.com/sudeakinci"><kbd><br>&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://wsrv.nl/?url=https://github.com/sudeakinci.png&w=200&h=200&fit=cover&mask=circle" width="96" height="96" alt="sudeakinci">&nbsp;&nbsp;&nbsp;&nbsp;<br><br><b>@sudeakinci</b><br><br></kbd></a>
&nbsp;
<a href="https://github.com/Avassaa"><kbd><br>&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://wsrv.nl/?url=https://github.com/Avassaa.png&w=200&h=200&fit=cover&mask=circle" width="96" height="96" alt="Avassaa">&nbsp;&nbsp;&nbsp;&nbsp;<br><br><b>@Avassaa</b><br><br></kbd></a>
&nbsp;
<a href="https://github.com/iremkrkaplan"><kbd><br>&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://wsrv.nl/?url=https://github.com/iremkrkaplan.png&w=200&h=200&fit=cover&mask=circle" width="96" height="96" alt="iremkrkaplan">&nbsp;&nbsp;&nbsp;&nbsp;<br><br><b>@iremkrkaplan</b><br><br></kbd></a>
&nbsp;
<a href="https://github.com/Chillyfeely"><kbd><br>&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://wsrv.nl/?url=https://github.com/Chillyfeely.png&w=200&h=200&fit=cover&mask=circle" width="96" height="96" alt="Chillyfeely">&nbsp;&nbsp;&nbsp;&nbsp;<br><br><b>@Chillyfeely</b><br><br></kbd></a>
</p>

<p align="center">
<sub>Forked from the <a href="https://github.com/Avassaa/Tauron_CSE491">team repository</a></sub>
</p>

</div>

---

<div align="center">

Tauron is an academic project. Its forecasts are not financial advice.

</div>
