# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Factory Inventory Management System — Vue 3 frontend, Python FastAPI backend, in-memory mock data (no database, no auth).

## Critical Tool Usage Rules

### Subagents
- **vue-expert**: MANDATORY for any `.vue` file creation or significant modification
- **code-reviewer**: After writing significant code
- **Explore**: For codebase structure, pattern searches
- **general-purpose**: Complex multi-step tasks

### Skills
- **backend-api-test**: When writing/modifying tests in `tests/backend/`

### MCP Tools
- **Always use `mcp__github__*`** for all GitHub operations (exception: local branch creation with `git checkout -b`)
- **Always use `mcp__playwright__*`** for browser testing — frontend: `http://localhost:3000`, API: `http://localhost:8001`

## Stack
- **Frontend**: Vue 3 + Composition API + Vite (port 3000)
- **Backend**: Python FastAPI + Pydantic v2 + uvicorn (port 8001)
- **Package managers**: `npm` (frontend), `uv` (backend)
- **Data**: JSON files in `server/data/` loaded into memory at startup via `server/mock_data.py`

## Quick Start

```bash
# Backend
cd server && uv run python main.py

# Frontend
cd client && npm install && npm run dev
```

## Running Tests

```bash
# All backend tests
cd server && uv run pytest ../tests/backend/ -v

# Single test file
uv run pytest ../tests/backend/test_dashboard.py -v

# Single test
uv run pytest ../tests/backend/test_dashboard.py::test_dashboard_summary_no_filters -v

# With coverage
uv run pytest ../tests/backend/ --cov=. --cov-report=term-missing
```

No frontend test suite exists.

## Architecture

### Data Flow
Filters live in `client/src/composables/useFilters.js` as shared reactive state. Views watch these refs and call `client/src/api.js` which builds `URLSearchParams` (skipping `"all"` values) and GETs from `http://localhost:8001/api`. FastAPI applies sequential filtering (warehouse → category → status → month) in `main.py` and returns Pydantic-validated responses.

### Filter System
4 global filters applied to all views via `useFilters.js`:
- **Time Period**: `2025-01` (month) or `Q1-2025` (quarter) — backend expands quarters to month list
- **Warehouse**: San Francisco, London, Tokyo, Shanghai
- **Category**: Circuit Boards, Sensors, Actuators, Controllers, Power Supplies
- **Order Status**: Delivered, Shipped, Processing, Backordered
- Filter value `"all"` bypasses that filter; inventory endpoints ignore month (no time dimension)

### Frontend Structure
- **Views** (`client/src/views/`): Dashboard, Inventory, Orders, Demand, Spending, Reports — each fetches data on mount and re-fetches on filter change
- **Composables** (`client/src/composables/`): `useFilters.js` (shared filter state), `useAuth.js` (mock user profile), `useI18n.js` (en/ja translations)
- **Components**: FilterBar, modals (ProductDetail, InventoryDetail, OrderDetail, BacklogDetail, CostDetail, ProfileDetails, Tasks), ProfileMenu, LanguageSwitcher
- **Reactivity pattern**: raw data in `ref()`, derived data in `computed()`, `watch()` on filter refs to trigger re-fetch

### Backend Structure
- `server/main.py`: All 13 API endpoints + Pydantic models + filtering logic in one file
- `server/mock_data.py`: Loads all JSON files into module-level dicts at import time
- Purchase orders persist only in-memory — data resets on server restart
- Tasks endpoint exists in frontend (`api.js`) but has no backend implementation

## API Endpoints
- `GET /api/inventory` — Filters: warehouse, category
- `GET /api/inventory/{id}`
- `GET /api/orders` — Filters: warehouse, category, status, month
- `GET /api/orders/{id}`
- `GET /api/dashboard/summary` — All 4 filters
- `GET /api/demand` — No filters
- `GET /api/backlog` — No filters; returns `has_purchase_order` flag
- `GET /api/reports/quarterly`
- `GET /api/reports/monthly-trends`
- `GET /api/spending/summary|monthly|categories|transactions`

## Common Issues
1. Use unique keys in `v-for` — use `sku`, `month`, `id`, never array index
2. Validate dates before `.getMonth()`: check `!isNaN(date.getTime())`
3. Update Pydantic models in `main.py` when changing JSON data structure
4. Inventory endpoints ignore month filter (no time dimension on stock data)
5. Revenue goals: $800K/month single, $9.6M YTD all months

## Design System
- Colors: Slate/gray (`#0f172a`, `#64748b`, `#e2e8f0`)
- Status: green/blue/yellow/red
- Charts: Custom SVG, CSS Grid layouts
- No emojis in UI
- Global styles in `client/src/App.vue`

## Code Style
- Comment non-obvious logic — explain the *why* (edge cases, constraints, workarounds), not the what
