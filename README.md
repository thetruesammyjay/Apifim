# Apifim

A Monetizable B2B market intelligence platform that gives financial institutions and
investment firms access to AI-powered candlestick forecasting via a managed REST API
and dashboard. Built on Pretrained on OHLCV K-line sequences
from 45+ global exchanges, Apifim lets quant teams run batch forecasts, backtest
strategies, and monitor trading signals across asset classes without managing any ML
infrastructure.


---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [User Roles](#user-roles)
- [Features](#features)
- [Database Schema](#database-schema)
- [API Reference](#api-reference)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Deployment](#deployment)
- [Design System](#design-system)
- [Model Integration](#model-integration)
- [License](#license)

---

## Overview

Apifim sits between the Kronos foundation model and enterprise clients. The platform
handles multi-tenancy, API key management, usage metering, billing, and data delivery
so that financial teams can access institutional-grade candlestick forecasts through a
clean REST API and dashboard without standing up any ML infrastructure themselves.

There are two distinct user surfaces:

- **Provider dashboard** (`/admin`): The platform operator controls all registered
  organizations, monitors platform-wide usage, manages plan tiers, and views aggregate
  revenue metrics.

- **Customer dashboard** (`/dashboard`): Each enterprise client manages their own
  forecasts, API keys, backtest runs, signal monitoring, and billing. No customer can
  access another customer's data.

---

## Architecture

### System Overview

```mermaid
graph TD
    A[Client Application] -->|Bearer API Key| B[Apifim REST API]
    B --> C[FastAPI Backend]
    C --> D[Aurora DSQL]
    C --> E[Kronos Foundation Model]
    E -->|OHLCV Forecast| C
    C -->|Real Market Data| F[Binance Public API]
    C -->|Equity Data| G[yfinance / Yahoo Finance]
    B --> H[Next.js Frontend]
    H --> I[Provider Dashboard /admin]
    H --> J[Customer Dashboard /dashboard]
    D --> C
```

### Multi-Tenant Data Flow

```mermaid
sequenceDiagram
    participant Client as Enterprise Client
    participant API as Apifim API
    participant DB as Aurora DSQL
    participant Model as Kronos Model
    participant Market as Market Data Source

    Client->>API: POST /v1/forecast (Bearer key)
    API->>DB: Validate API key, resolve org_id
    DB-->>API: org context + plan tier
    API->>DB: Check monthly request limit
    API->>Market: Fetch OHLCV (Binance or yfinance)
    Market-->>API: Raw K-line data
    API->>Model: KronosPredictor.predict(df, x_ts, y_ts)
    Model-->>API: Forecasted OHLCV array
    API->>DB: Write forecast_job record
    API-->>Client: JSON forecast response
```

### Provider vs Customer Access

```mermaid
graph LR
    subgraph Provider
        A[Platform Operator] --> B[/admin]
        B --> C[All Organizations]
        B --> D[Platform Usage Aggregate]
        B --> E[Revenue Overview]
        B --> F[Org Drilldown]
    end

    subgraph Customer
        G[Enterprise Client] --> H[/dashboard]
        H --> I[Own Forecasts]
        H --> J[Own API Keys]
        H --> K[Own Backtest Results]
        H --> L[Own Billing]
    end
```

### Database Entity Relationships

```mermaid
erDiagram
    ORGANIZATIONS ||--o{ USERS : has
    ORGANIZATIONS ||--o{ API_KEYS : owns
    ORGANIZATIONS ||--o{ FORECAST_JOBS : submits
    ORGANIZATIONS ||--o{ BACKTEST_RESULTS : stores
    ORGANIZATIONS ||--o{ USAGE_EVENTS : generates
    API_KEYS ||--o{ FORECAST_JOBS : authenticates
    API_KEYS ||--o{ USAGE_EVENTS : tracks

    ORGANIZATIONS {
        uuid id PK
        text name
        text plan_tier
        int monthly_request_limit
        timestamptz created_at
    }

    USERS {
        uuid id PK
        uuid org_id FK
        text email
        text role
        timestamptz created_at
    }

    API_KEYS {
        uuid id PK
        uuid org_id FK
        text key_hash
        text label
        bool is_active
        timestamptz last_used_at
        timestamptz created_at
    }

    FORECAST_JOBS {
        uuid id PK
        uuid org_id FK
        uuid api_key_id FK
        text ticker
        text timeframe
        int pred_len
        text status
        jsonb result
        timestamptz created_at
        timestamptz completed_at
    }

    BACKTEST_RESULTS {
        uuid id PK
        uuid org_id FK
        text ticker
        int lookback
        int pred_len
        float sharpe_ratio
        float max_drawdown
        float win_rate
        jsonb result_data
        timestamptz created_at
    }

    USAGE_EVENTS {
        uuid id PK
        uuid org_id FK
        uuid api_key_id FK
        text event_type
        timestamptz created_at
    }
```

### Forecast Pipeline

```mermaid
flowchart TD
    A[Incoming Forecast Request] --> B{Asset Type?}
    B -->|Crypto| C[Binance Public REST API]
    B -->|Equity| D[yfinance / Yahoo Finance]
    C --> E[Raw OHLCV DataFrame]
    D --> E
    E --> F[Normalize and Window - last 400 candles]
    F --> G{Model Tier}
    G -->|Fast| H[Kronos-mini - context 2048]
    G -->|Balanced| I[Kronos-small - context 512]
    G -->|Accurate| J[Kronos-base - context 512]
    H --> K[KronosPredictor.predict]
    I --> K
    J --> K
    K --> L[Probabilistic Forecast - P5 P50 P95]
    L --> M[Write to forecast_jobs table]
    M --> N[Return JSON to client]
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 15 (App Router), Tailwind CSS |
| Backend | FastAPI (Python 3.11) |
| Database | Aurora DSQL (PostgreSQL-compatible) |
| AI Model | Kronos (NeoQuasar/Kronos-small, Hugging Face) |
| Market Data | Binance Public REST API, yfinance |
| Auth | NextAuth.js (JWT, API key management) |
| Charts | lightweight-charts v5 (TradingView) |
| Monorepo | Turborepo + pnpm |
| Frontend Deployment | Vercel |
| Backend Deployment | Railway or Render |
| Design System | Nothing Design (Space Grotesk, Space Mono, Doto) |

---

## User Roles

### Platform Operator (Provider)

Accesses `/admin`. Manages the entire platform across all tenants.

| Capability | Description |
|---|---|
| Organization management | View, suspend, upgrade, or delete any org |
| Platform usage monitoring | Aggregate request volume, top consumers |
| Revenue overview | MRR by plan tier, monthly growth |
| Org drilldown | View any org's full usage, keys, and jobs |
| Global API key oversight | See all active keys across all tenants |

### Enterprise Client (Customer)

Accesses `/dashboard`. Scoped entirely to their own organization.

| Role | Capabilities |
|---|---|
| Admin | Full org access, key management, billing, team management |
| Analyst | Forecast console, backtesting, signal monitoring, read-only keys |
| Viewer | Read-only access to dashboards and results |

---

## Features

### Provider Dashboard (`/admin`)

- Organizations table with name, plan tier, monthly request count, status, and actions
- Platform usage charts: aggregate request volume across all orgs, top consumer ranking
- Revenue overview: MRR broken down by plan tier (Starter / Growth / Enterprise)
- Org detail drilldown: click any organization to inspect their usage, active keys, and
  recent forecast jobs
- One-click org suspension and plan upgrade controls

### Customer Dashboard (`/dashboard`)

**Overview**
KPI cards for total forecasts run, API calls this month, active signals, and model
accuracy. Recent forecasts table and asset breakdown by class.

**Forecast Console**
Asset search by ticker (e.g. `BTCUSDT`, `AAPL`, `XSHG:600977`). Real-time OHLCV
candlestick chart pulling live data from Binance or yfinance. Kronos forecast overlay
showing the median path (white dashed line) and translucent P5 to P95 confidence band.
Configurable prediction horizon (30 / 60 / 120 candles) and timeframe (1m to 1D).
Model tier selector: Kronos-mini, Kronos-small, Kronos-base.

**Backtesting Studio**
Upload or pull historical OHLCV data. Configure lookback window, prediction length,
sampling temperature, and top-p. Output: cumulative return curve, Sharpe ratio, max
drawdown, win rate, and trade log table. Results persist to Aurora DSQL and are
downloadable as CSV.

**Signal Monitor**
Filterable table of active trading signals with direction (long/short), confidence score,
asset class, and timestamp. Confidence visualized as segmented bar.

**API Keys**
Generate, reveal, copy, and revoke API keys. 30-day request sparkline per key.
Quick-start code snippets for Python, JavaScript, and cURL.

**Settings and Billing**
Org details, plan comparison table, invoice history, team management, notification
toggles, and security settings (2FA, session management).

---

## Database Schema

```sql
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- Organizations (tenants)
CREATE TABLE organizations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  plan_tier TEXT NOT NULL DEFAULT 'starter',
  monthly_request_limit INTEGER NOT NULL DEFAULT 1000,
  is_active BOOLEAN NOT NULL DEFAULT TRUE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Users
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
  email TEXT UNIQUE NOT NULL,
  role TEXT NOT NULL DEFAULT 'analyst',
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- API Keys
CREATE TABLE api_keys (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
  key_hash TEXT UNIQUE NOT NULL,
  label TEXT,
  is_active BOOLEAN NOT NULL DEFAULT TRUE,
  last_used_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Forecast Jobs
CREATE TABLE forecast_jobs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
  api_key_id UUID REFERENCES api_keys(id),
  ticker TEXT NOT NULL,
  timeframe TEXT NOT NULL,
  pred_len INTEGER NOT NULL,
  model_tier TEXT NOT NULL DEFAULT 'kronos-small',
  status TEXT NOT NULL DEFAULT 'pending',
  result JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  completed_at TIMESTAMPTZ
);

-- Backtest Results
CREATE TABLE backtest_results (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
  ticker TEXT NOT NULL,
  lookback INTEGER NOT NULL,
  pred_len INTEGER NOT NULL,
  sharpe_ratio FLOAT,
  max_drawdown FLOAT,
  win_rate FLOAT,
  result_data JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Usage Events
CREATE TABLE usage_events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
  api_key_id UUID REFERENCES api_keys(id),
  event_type TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_forecast_jobs_org_id ON forecast_jobs(org_id);
CREATE INDEX idx_usage_events_org_id ON usage_events(org_id);
CREATE INDEX idx_usage_events_created_at ON usage_events(created_at);
CREATE INDEX idx_api_keys_org_id ON api_keys(org_id);
```

---

## API Reference

All endpoints require `Authorization: Bearer <api_key>` unless marked public.

### Forecast

| Method | Endpoint | Description |
|---|---|---|
| POST | `/v1/forecast` | Single asset forecast |
| POST | `/v1/forecast/batch` | Batch forecast up to 50 assets |
| GET | `/v1/forecast/{job_id}` | Poll async job status and result |

**POST `/v1/forecast` request body**

```json
{
  "ticker": "BTCUSDT",
  "timeframe": "1h",
  "pred_len": 60,
  "lookback": 400,
  "model_tier": "kronos-small",
  "sample_count": 10
}
```

**Response**

```json
{
  "job_id": "uuid",
  "status": "completed",
  "ticker": "BTCUSDT",
  "forecast": [
    {
      "timestamp": "2026-06-25T10:00:00Z",
      "open": 64200.5,
      "high": 64580.0,
      "low": 63900.2,
      "close": 64350.1,
      "p5_close": 63100.0,
      "p95_close": 65600.0
    }
  ]
}
```

### Backtest

| Method | Endpoint | Description |
|---|---|---|
| POST | `/v1/backtest` | Submit a backtest run |
| GET | `/v1/backtest/{id}` | Get backtest result |
| GET | `/v1/backtest` | List org backtest history |

### Signals

| Method | Endpoint | Description |
|---|---|---|
| GET | `/v1/signals` | List active signals for the org |

### Usage

| Method | Endpoint | Description |
|---|---|---|
| GET | `/v1/usage` | Org usage summary (current period) |
| GET | `/v1/usage/history` | Daily usage breakdown (last 30 days) |

### API Keys

| Method | Endpoint | Description |
|---|---|---|
| GET | `/v1/keys` | List all keys for the org |
| POST | `/v1/keys` | Generate a new API key |
| DELETE | `/v1/keys/{id}` | Revoke a key |

---

## Project Structure

```
apifim/
  apps/
    web/
      app/
        (auth)/
          login/page.tsx
          register/page.tsx
        (admin)/
          layout.tsx
          page.tsx
          organizations/
            page.tsx
            [org_id]/page.tsx
          usage/page.tsx
          revenue/page.tsx
        (dashboard)/
          layout.tsx
          page.tsx
          forecast/
            page.tsx
            [ticker]/page.tsx
          backtest/page.tsx
          signals/page.tsx
          api-keys/page.tsx
          settings/page.tsx
      components/
        ui/
          card.tsx
          button.tsx
          badge.tsx
          segmented-bar.tsx
          instrument-widget.tsx
        charts/
          candlestick.tsx
          return-curve.tsx
          usage-sparkline.tsx
        forecast/
          asset-search.tsx
          timeframe-selector.tsx
          model-selector.tsx
          forecast-panel.tsx
        admin/
          org-table.tsx
          platform-usage-chart.tsx
          revenue-chart.tsx
        layout/
          sidebar.tsx
          topbar.tsx
      lib/
        api.ts
        aurora.ts
        auth.ts
      styles/
        globals.css
        fonts.ts
    api/
      main.py
      config.py
      database.py
      auth/
        middleware.py
        routes.py
      forecast/
        routes.py
        service.py
        schemas.py
      backtest/
        routes.py
        service.py
        schemas.py
      signals/
        routes.py
        service.py
      usage/
        routes.py
        service.py
      admin/
        routes.py
        service.py
      model/
        kronos.py
        tokenizer.py
        predictor.py
      requirements.txt
      Dockerfile
  packages/
    types/
    ui/
    config/
      tailwind/
      eslint/
      typescript/
  db/
    schema.sql
    migrations/
  turbo.json
  pnpm-workspace.yaml
  package.json
  .env.example
  README.md
```

---

## Getting Started

### Prerequisites

- Node.js 20+
- Python 3.11+
- pnpm 9+
- An Aurora DSQL cluster (or local PostgreSQL for development)

### Installation

```bash
git clone https://github.com/thetruesammyjay/apifim
cd apifim
pnpm install
```

### Database Setup

```bash
psql $DATABASE_URL -f db/schema.sql
```

### Backend Setup

```bash
cd apps/api
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

### Frontend Setup

```bash
cd apps/web
pnpm dev
```

The app will be available at `http://localhost:3000`.

Provider dashboard: `http://localhost:3000/admin`  
Customer dashboard: `http://localhost:3000/dashboard`

---

## Environment Variables

```bash
# Aurora DSQL
DATABASE_URL=postgresql://...

# Kronos (Hugging Face or local path)
KRONOS_TOKENIZER_PATH=NeoQuasar/Kronos-Tokenizer-base
KRONOS_MODEL_PATH=NeoQuasar/Kronos-small

# Market Data
BINANCE_BASE_URL=https://api.binance.com

# Auth
NEXTAUTH_SECRET=
NEXTAUTH_URL=http://localhost:3000

# API
NEXT_PUBLIC_API_URL=http://localhost:8000

# Stripe
STRIPE_SECRET_KEY=
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
```

---

## Deployment

### Frontend (Vercel)

```bash
vercel --prod
```

Connect the `apps/web` directory to a Vercel project and set all `NEXT_PUBLIC_*`
environment variables in the Vercel dashboard.

### Backend (Railway or Render)

The `apps/api/Dockerfile` is production-ready. Set all backend environment variables
in your Railway or Render service configuration and point the deploy to `apps/api/`.

### Aurora DSQL

Provision an Aurora DSQL cluster from the AWS Console. Run `db/schema.sql` against
the cluster endpoint. Use the cluster endpoint as `DATABASE_URL` in both backend and
frontend server-side environments.

---

## Design System

Apifim uses the Nothing design language throughout: monochrome, typographic, industrial.

**Font Stack**

| Role | Font | Usage |
|---|---|---|
| Display | Doto | Hero metrics, large numbers |
| Body | Space Grotesk | All UI text, headings, paragraphs |
| Mono | Space Mono | Labels (ALL CAPS), tickers, API keys, numerical data |

**Color Tokens**

```css
:root {
  --color-bg: #0A0A0A;
  --color-surface: #111111;
  --color-border: #1A1A1A;
  --color-text-primary: #F5F5F5;
  --color-text-secondary: #888888;
  --color-text-metadata: #555555;
  --color-accent: #FFFFFF;
  --color-red: #D71921;
  --color-green: #1DB954;
  --color-amber: #F59E0B;
}
```

Red (`#D71921`) is reserved for alerts, errors, and bearish price movement requiring
immediate attention. It is not a decorative color.

---

## Model Integration

Apifim wraps the Kronos foundation model via `KronosPredictor` from the
[Kronos repository](https://github.com/shiyu-coder/Kronos) (AAAI 2026).

**Available Model Tiers**

| Tier | Model | Context | Params | Use Case |
|---|---|---|---|---|
| Fast | Kronos-mini | 2048 | 4.1M | High-frequency, low-latency |
| Balanced | Kronos-small | 512 | 24.7M | Standard production workloads |
| Accurate | Kronos-base | 512 | 102.3M | Research and high-precision runs |

**Forecast Input**

The predictor accepts a pandas DataFrame with columns `['open', 'high', 'low', 'close',
'volume']` plus timestamp arrays for the historical window and prediction horizon. Market
data is fetched from Binance (crypto) or yfinance (equities) in real time before each
prediction run.

**Probabilistic Forecasting**

Setting `sample_count > 1` with `T=1.0, top_p=0.9` generates multiple forecast paths
from the autoregressive model. The platform computes P5, P50, and P95 percentiles across
sampled paths and returns all three in the API response for confidence band rendering in
the dashboard.

---

## License

MIT License. See [LICENSE](LICENSE) for details.