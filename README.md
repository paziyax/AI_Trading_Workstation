# AI Trading Workstation

A visually stunning AI-powered trading workstation that streams live market data, simulates portfolio trading, and integrates an LLM chat assistant that can analyze positions and execute trades via natural language.

Built entirely by coding agents as a capstone project for an agentic AI coding course.

## Features

- **Live price streaming** via SSE with green/red flash animations
- **Simulated portfolio** — $10k virtual cash, market orders, instant fills
- **Portfolio visualizations** — heatmap (treemap), P&L chart, positions table
- **AI chat assistant** — analyzes holdings, suggests and auto-executes trades
- **Watchlist management** — track tickers manually or via AI
- **Dark terminal aesthetic** — Bloomberg-inspired, data-dense layout

## Architecture

Single Docker container serving everything on port 8000:

- **Frontend**: Next.js (static export) with TypeScript and Tailwind CSS
- **Backend**: FastAPI (Python/uv) with SSE streaming
- **Database**: SQLite with lazy initialization
- **AI**: LiteLLM → OpenRouter (DeepSeek V4.1 Flash 1017) with structured outputs
- **Market data**: Built-in GBM simulator (default) or Massive API (optional)

## Quick Start

```bash
# Clone and configure
cp .env.example .env
# Add your OPENROUTER_API_KEY to .env

# Run with Docker
docker build -t finally .
docker run -v finally-data:/app/data -p 8000:8000 --env-file .env finally

# Open http://localhost:8000
```

## Run with Docker

The app ships as one container (FastAPI serving the static Next.js export) on port 8000.
Build once, then use the start/stop scripts:

```bash
# macOS / Linux
cp .env.example .env               # first run only; add OPENROUTER_API_KEY
./scripts/start_mac.sh --build     # build + start detached
./scripts/stop_mac.sh              # stop and remove the container
```

```powershell
# Windows PowerShell
Copy-Item .env.example .env        # first run only; add OPENROUTER_API_KEY
.\scripts\start_windows.ps1 -Build
.\scripts\stop_windows.ps1
```

Open **http://localhost:8000**. The SQLite database lives in the named volume
`finally-data` mounted at `/app/data`, so it survives restarts and rebuilds; the stop
scripts never delete it. To reset the portfolio, stop the container and run
`docker volume rm finally-data`. Full details: [scripts/README.md](scripts/README.md).

Compose users can run `docker compose up -d --build` instead.

## Run Locally (No Docker)

Start from the repo root and `cd backend` first, so the relative paths resolve.

**Real market data** — needs a Massive key in `.env` and a paid plan:

```powershell
cd backend
uv run --module uvicorn app.main:app --port 8000
```

**Simulator (fake prices, free, no key needed)** — add one line before the same command:

```powershell
cd backend
$env:MARKET_DATA_SOURCE="simulator"
uv run --module uvicorn app.main:app --port 8000
```

Open **http://localhost:8000**. The frontend is served from `frontend/out`; if the page is
blank, build it once with `npm --prefix frontend run build`.

A `$env:` value always wins over `.env`, so the simulator line never touches your keys.

Use `--module uvicorn`. Windows Smart App Control blocks the `uvicorn.exe` shim.

> With a free **Basic** Massive key the first command shows frozen prices, because Basic is
> end-of-day only. Use the simulator command, or move to a plan that includes snapshots.

## Deploy to AWS

The app is **one always-on container**, which decides where it can run. It needs a long-lived
SSE connection, a background task repolling prices every ~500ms, and a real disk for
`finally.db`. Serverless options cannot provide any of those.

**Recommended: Amazon Lightsail VPS, $7/month** — 1 GB RAM, 2 vCPU, 40 GB SSD, 2 TB transfer.
Same image, same volume, no code changes.

1. Create a Lightsail instance (Ubuntu 24.04, $7 plan) and attach a static IP.
2. Install Docker, clone the repo, then `cp .env.example .env` and add `OPENROUTER_API_KEY`
   (and optionally `MASSIVE_API_KEY`).
3. Build and run exactly as you would locally:
   ```bash
   docker build -t finally .
   docker run -d --name finally -v finally-data:/app/data -p 8000:8000 --env-file .env finally
   ```
4. Put Caddy or nginx in front to serve HTTPS on 443 and proxy to port 8000.

`finally-data` is a Docker volume on the instance's SSD, so the portfolio survives reboots and
redeploys.

| Option | Monthly | Use when |
|---|---|---|
| **Lightsail VPS** (recommended) | **$7** | Default choice; SSE, background task and SQLite all work |
| Lightsail Containers | $7 | You want a managed HTTPS URL instead of running a proxy |
| ECS Express Mode (Fargate) | $25–40 | You need horizontal autoscaling; includes a ~$16 load balancer |
| Lambda / Lambda Web Adapter | — | **Not suitable** — no long-lived connections, no background process, no persistent disk |
| App Runner | — | **Closed to new customers** on 30 April 2026 |

Prices are us-east-1 on-demand as of November 2026.

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `OPENROUTER_API_KEY` | Yes | OpenRouter API key for AI chat |
| `MASSIVE_API_KEY` | No | Massive (Polygon.io) key for real market data; omit to use simulator |
| `MARKET_DATA_SOURCE` | No | `auto` (default), `massive` or `simulator` |
| `MASSIVE_PLAN` | No | Your Massive tier: `basic` (default), `starter`, `developer`, `advanced` |
| `LLM_MOCK` | No | Set `true` for deterministic mock LLM responses (testing) |

## Market Data: Simulator or Massive

The app ships with a **built-in simulator**, so it works with no market data account at all.
Massive is optional and is only called when you configure it.

| Want | Configure |
|---|---|
| Fake prices — free, ~2 updates/sec, runs 24/7 | leave `MASSIVE_API_KEY` empty, or set `MARKET_DATA_SOURCE=simulator` |
| Real prices | set `MASSIVE_API_KEY=...` and `MASSIVE_PLAN=<your tier>` |
| Force a specific source | `MARKET_DATA_SOURCE=simulator` or `MARKET_DATA_SOURCE=massive` |

- The default is `MARKET_DATA_SOURCE=auto`: a key means Massive, no key means the simulator.
- `MARKET_DATA_SOURCE=massive` with an empty key fails at startup instead of silently falling back.
- `MASSIVE_PLAN` must match what you actually bought. The backend picks its data mode from the plan,
  not from the key alone.
- These values work in `.env` or in your shell. A shell value always wins, so `.env` is never
  overwritten.

### Which Massive plan gives real intraday prices

| Plan | Price | Data recency | Produces live prices? |
|---|---|---|---|
| Basic | free | end of day | **No** — end-of-day bars, refreshed every 30 min |
| Starter | $29/mo | 15-minute delayed | delayed only |
| Developer | $79/mo | 15-minute delayed | delayed only |
| Advanced | $199/mo | real time | **Yes** |

A Basic key authenticates fine but is **not entitled to snapshots**, so the backend falls back to
end-of-day mode and prices look frozen. If the UI shows no prices, check `/api/health`:
`"mode": "eod"` means the plan is too low; `"mode": "simulator"` means the simulator is running.
Full entitlement table: [planning/archive/MASSIVE_API.md](planning/archive/MASSIVE_API.md).

## Project Structure

```
finally/
├── frontend/    # Next.js static export
├── backend/     # FastAPI uv project
├── planning/    # Project documentation and agent contracts
├── test/        # Playwright E2E tests
├── db/          # SQLite volume mount (runtime)
└── scripts/     # Start/stop helpers
```

## OpenCode GitHub bot

This repository is wired to the OpenCode GitHub App. Comment `/oc` (or `/opencode`) on an issue or pull request to have the agent run a task, and every pull request that is not a draft gets an automatic review. See [OpenCode GitHub Integration](.github/OPENCODE_GITHUB.md) for how it works, required setup, and troubleshooting.

## License

See [LICENSE](LICENSE).
