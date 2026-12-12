# Agent Setup & Verification Runbook (`AGENTS.md`)

Welcome! When someone clones this repository on **macOS, Linux, or Windows** and asks *"make sure this will work for me"* (or asks to set up the project), follow the 5-step runbook below in order.

> **Read [rules.md](rules.md) before creating or editing recipes or running grocery hauls.**

---

## 1. Repository Layout

```text
.
├── AGENTS.md          # Setup runbook, MCP rules, & secret hygiene (this file)
├── GEMINI.md          # Imports @AGENTS.md for Gemini CLI auto-discovery
├── CLAUDE.md          # Imports @AGENTS.md for Claude Code auto-discovery
├── rules.md           # Recipe templates, metric/bullet rules, & 3-way MCP load balancing
├── favorites.md       # Index page linking to favorite recipes in recipes/
├── personal-deals.md  # Optional local Mijn Bonus Box / Mijn PLUS overrides (gitignored)
├── cache/             # Local deal/price cache with expiry deadlines (contents gitignored; README.md tracked)
├── recipes/           # Individual metric recipe Markdown files (kebab-case.md)
├── .env.template      # Safe template of environment variables & optional token paths
├── .env               # Local-only config & secrets (gitignored — NEVER commit)
└── .gitignore         # Excludes .env, *tokens*.json, personal-deals.md, mcp_config.json, .mcp.json
```

---

## 2. Setup & Verification Runbook

### Step 1: Pre-flight Checks

Run read-only environment checks before changing anything:

1. **Detect OS**:
   - macOS / Linux: `uname -s` (`Darwin` or `Linux`)
   - Windows (PowerShell): `$PSVersionTable.OS` or `[System.Environment]::OSVersion`
2. **Check Node.js, npm, Python, Docker, & PostgreSQL**:
   - Run `node -v` and `npm -v`. **Node.js ≥ 24** is required (`mcp-remote`, `open-supermarkets`, optional `albert-heijn-mcp`).
   - Run `python3 --version` (or `py -3 --version` on Windows). **Python ≥ 3.10** is required if running `nl-supermarkt-mcp` locally without Docker.
   - Run `docker info` to check whether Docker Desktop / Docker Engine is installed and running (recommended for `nl-supermarkt-mcp` + its PostgreSQL database).
   - If Docker is not installed/running, check whether local PostgreSQL is installed and accepting connections (`command -v psql`, `brew services list` on macOS, or `pg_isready -h 127.0.0.1 -p 5432` / `5433`). **`nl-supermarkt-mcp` cannot run without a live PostgreSQL server.**
3. **Resolve real binary & global package paths** *(never hardcode `/opt/homebrew/...` or `/usr/local/...`)*:
   - macOS / Linux: `command -v node`, `npm root -g`, `command -v python3`
   - Windows (PowerShell): `(Get-Command node).Source`, `npm root -g`, `(Get-Command python).Source`
4. **Inspect MCP client configuration**:
   - **Antigravity**: `~/.gemini/config/mcp_config.json` (Windows: `%USERPROFILE%\.gemini\config\mcp_config.json`)
   - **Gemini CLI**: `~/.gemini/settings.json` (`"mcpServers"` object; Windows: `%USERPROFILE%\.gemini\settings.json`)
   - **Claude Code**: `~/.claude.json` (`"mcpServers"` object for user-scoped servers) or project-local `.mcp.json` in this repository root (gitignored)
   - **Claude Desktop**: `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS), `~/.config/Claude/claude_desktop_config.json` (Linux), or `%APPDATA%\Claude\claude_desktop_config.json` (Windows)
   - Note: A terminal sandbox may block shell access to `~/.gemini/`, `~/.claude.json`, or Claude Desktop's config directory. If so, use file tools if permitted or ask the user to view/edit their MCP config directly.
   - Check which servers already exist (`nl-supermarkt`, `open-supermarkets`, `besparro`, optional `ah-account-*` / `jumbo`) and whether their configured paths match the resolved binaries.
5. **Check `.env` vs `.env.template`**:
   - Check whether `.env` exists and which variable names are present—**never print or paste secret values** (such as `JUMBO_REFRESH_TOKEN` or `DB_PASSWORD`) into chat.
6. **Verify `.gitignore`**:
   - Confirm `.gitignore` excludes `.env`, `.env.*` (while allowing `!.env.template`), `*tokens*.json`, `tokens*.json.lock`, `personal-deals.md`, `mcp_config.json`, `.mcp.json`, and `cache/*` (with `!cache/README.md`).

---

### Step 2: Interview the User Before Editing

Ask the user these questions before creating/editing `.env` or the MCP config:

1. **Location, close-by stores & jump threshold**:
   - What city/neighborhood (and optional street/postal area) should be set as `SUPERMARKET_LOCATION`?
   - Which supermarkets (`PREFERRED_STORES`) do they shop at? Valid `besparro` store slugs:
     `albert-heijn`, `plus`, `jumbo`, `lidl`, `aldi`, `dirk`, `hoogvliet`, `vomar`, `dekamarkt`, `poiesz`, `spar`, `coop`, `ekoplaza`, `picnic`.
   - Which specific stores/branches are **close by** (`NEARBY_STORES`) to their location—ordered from closest/primary store to secondary nearby options (e.g., `"albert-heijn (Almere Poort, 3 min walk), plus (Almere Poort, 5 min walk), lidl (Almere Stad, 10 min bike)"`)—so agents can calculate practical routes? *(If unsure, offer to check nearby branches via `nl-supermarkt:vind_winkels` once configured.)*
   - What **minimum savings ("jump" amount)** in EUR (`STORE_JUMP_MIN_SAVINGS`, default `"2.00"`) makes it worth making an extra trip/stop to another store instead of consolidating everything at their closest/primary store?
2. **Joybuy for specialty pantry items**:
   - Should **Joybuy** (`INCLUDE_JOYBUY="true"` / `"false"`) be included as a store option for shelf-stable and specialty pantry items (sauces, spices, rice wines, rock sugar, oils, dry goods)?
3. **MCP servers to configure**:
   - **Non-account public servers (recommended, zero ToS risk)**:
     - **`nl-supermarkt`** (`Samvox1/nl-supermarkt-mcp`): Primary bulk/discovery server with no rate limit (12+ NL supermarkets & drogisterijen, weekly folders, price history, route planning). Ask whether they want Docker Compose (recommended) or local Python venv + PostgreSQL.
     - **`open-supermarkets`** (`abracadabra50/open-supermarkets`): Fast secondary cross-check + anonymous Albert Heijn CLI lookup (`supermarket search --provider ah --json`).
     - **`besparro`**: Final batched `price_text_list`, `optimize_basket`, and AH/Jumbo `get_cart_links`.
   - **Optional personal-account servers (ToS note)**:
     - Unofficial account-authenticated integrations (`albert-heijn-mcp` for 1–2 AH accounts, `Robert-SD/jumbo-mcp` for Jumbo) may conflict with retailer Terms of Service. Mention this clearly and offer gitignored **`personal-deals.md`** (user-pasted / browser-checked *Mijn Bonus Box* & *Mijn PLUS* offers) as the zero-risk alternative. Only configure account MCPs if the user explicitly asks for them.
4. **Pantry basics in stock**:
   - Which long-term pantry basics do they usually keep in stock (e.g., neutral oil, olive oil, soy sauce, vinegar, salt, black pepper, spices, rice, flour, sugar, garlic, onions) so future hauls avoid redundant purchases and calculate cleaner routes? *(Agents will also prompt before finalizing a haul if any recipe's long-term items are already in stock.)*

---

### Step 3: Install & Configure

1. **Install chosen npm packages** (skip any already installed under `npm root -g`):
   - **Besparro remote proxy & `nl-supermarkt` SSE bridge:**
     ```bash
     npm install -g mcp-remote
     ```
   - **Open Supermarkets (MCP + `supermarket` CLI):**
     ```bash
     npm install -g open-supermarkets
     ```
   - **Optional Albert Heijn MCP (only if explicitly requested):**
     ```bash
     npm install -g albert-heijn-mcp
     ```
   - Verify entrypoints exist before writing config: `<RESOLVED_NPM_ROOT_G>/mcp-remote/dist/proxy.js` and `<RESOLVED_NPM_ROOT_G>/open-supermarkets/dist/mcp-server.js`.

2. **Install `Samvox1/nl-supermarkt-mcp`**:
   - Clone into `~/.local/share/nl-supermarkt-mcp` (Windows: `%USERPROFILE%\.local\share\nl-supermarkt-mcp`):
     - macOS / Linux:
       ```bash
       git clone https://github.com/Samvox1/nl-supermarkt-mcp.git "$HOME/.local/share/nl-supermarkt-mcp"
       ```
     - Windows (PowerShell):
       ```powershell
       git clone https://github.com/Samvox1/nl-supermarkt-mcp.git "$env:USERPROFILE\.local\share\nl-supermarkt-mcp"
       ```
   - **Option A — With Docker running (recommended)**:
     ```bash
     cd ~/.local/share/nl-supermarkt-mcp
     docker compose up -d
     ```
     Configure `"nl-supermarkt"` via `mcp-remote` pointing to `http://localhost:8000/sse --allow-http`.
   - **Option B — Without Docker (local Python ≥ 3.10 venv + local PostgreSQL service)**:
     - Create a venv and install runtime packages:
       - macOS / Linux:
         ```bash
         cd ~/.local/share/nl-supermarkt-mcp
         python3 -m venv venv
         ./venv/bin/pip install "mcp>=1.0.0,<2.0.0" httpx psycopg2-binary requests uvicorn starlette sse-starlette
         ```
       - Windows (PowerShell):
         ```powershell
         cd "$env:USERPROFILE\.local\share\nl-supermarkt-mcp"
         python -m venv venv
         .\venv\Scripts\pip.exe install "mcp>=1.0.0,<2.0.0" httpx psycopg2-binary requests uvicorn starlette sse-starlette
         ```
     - **Install, start, and initialize local PostgreSQL** (`nl-supermarkt-mcp` queries PostgreSQL on every tool call):
       - **macOS (Homebrew)**:
         ```bash
         brew install postgresql@15
         brew services start postgresql@15
         createuser -s postgres || true
         createdb -U postgres supermarkt_db
         psql -U postgres -d supermarkt_db -f ~/.local/share/nl-supermarkt-mcp/docker/init.sql
         ```
       - **Linux (Debian/Ubuntu)**:
         ```bash
         sudo apt update && sudo apt install -y postgresql
         sudo systemctl enable --now postgresql
         sudo -u postgres createdb supermarkt_db
         sudo -u postgres psql -d supermarkt_db -f ~/.local/share/nl-supermarkt-mcp/docker/init.sql
         ```
       - **Port & env var note**: Standard local PostgreSQL listens on port **`5432`** (whereas `src/server.py` and `sync_prices.py` default to `5433`, and `sync_folderz.py` defaults to `DB_HOST=db`, `DB_PORT=5432`, `DB_PASSWORD=supermarkt123`). Set `DB_HOST="127.0.0.1"`, `DB_PORT="5432"` (or `"5433"` if your Postgres uses 5433), `DB_NAME="supermarkt_db"`, `DB_USER="postgres"`, and `DB_PASSWORD=""` consistently in your MCP config `"env"` block and when running sync scripts.
     - Configure `"nl-supermarkt"` via stdio using `<RESOLVED_VENV_PYTHON>` with `["-m", "src.server"]` and `PYTHONPATH` set to `<RESOLVED_NL_SUPERMARKT_DIR>`.

3. **Create or update `.env` safely**:
   - If `.env` does not exist yet, copy `.env.template` to `.env`. **Never overwrite an existing `.env` or delete existing secrets.**
   - Set `SUPERMARKET_LOCATION`, `PREFERRED_STORES`, `NEARBY_STORES`, `STORE_JUMP_MIN_SAVINGS`, `INCLUDE_JOYBUY`, and `PANTRY_BASICS` from Step 2.
   - Only add `AH_ACCOUNT_*_TOKENS_PATH` or `JUMBO_REFRESH_TOKEN` if the user explicitly requested personal-account MCPs.

4. **Update MCP config using resolved OS paths**:
   - Update the user's active MCP client config while preserving unrelated existing servers:
     - **Antigravity**: `~/.gemini/config/mcp_config.json` (Windows: `%USERPROFILE%\.gemini\config\mcp_config.json`)
     - **Gemini CLI**: `~/.gemini/settings.json` (Windows: `%USERPROFILE%\.gemini\settings.json`)
     - **Claude Code**: `~/.claude.json` (`"mcpServers"` object), project-local `.mcp.json` (gitignored), or `claude mcp add-json`
     - **Claude Desktop**: `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS), `~/.config/Claude/claude_desktop_config.json` (Linux), or `%APPDATA%\Claude\claude_desktop_config.json` (Windows)
   - Use **resolved absolute paths** from Step 1 (no `$HOME` or `/opt/homebrew/...` placeholders inside JSON; on Windows use forward slashes or escaped backslashes).
   - If sandbox restrictions block writing outside the workspace, print the exact ready-to-paste JSON block with resolved paths and guide the user to save it in their client's MCP config (e.g., **Additional Options `...` > MCP Servers** in Antigravity, or the corresponding Claude/Gemini config file). For Claude Code, writing project-local `.mcp.json` (which is gitignored) is also an option if the user prefers project-scoped config.

   Reference `mcpServers` structure (replace `<RESOLVED_...>` with actual paths from Step 1):

   ```json
   {
     "mcpServers": {
       "nl-supermarkt": {
         "command": "<RESOLVED_VENV_PYTHON>",
         "args": ["-m", "src.server"],
         "env": {
           "PYTHONPATH": "<RESOLVED_NL_SUPERMARKT_DIR>",
           "DB_HOST": "127.0.0.1",
           "DB_PORT": "5432",
           "DB_NAME": "supermarkt_db",
           "DB_USER": "postgres",
           "DB_PASSWORD": ""
         }
       },
       "open-supermarkets": {
         "command": "<RESOLVED_NODE_BIN>",
         "args": [
           "<RESOLVED_NPM_ROOT_G>/open-supermarkets/dist/mcp-server.js"
         ]
       },
       "besparro": {
         "command": "<RESOLVED_NODE_BIN>",
         "args": [
           "<RESOLVED_NPM_ROOT_G>/mcp-remote/dist/proxy.js",
           "https://api.besparro.com/mcp"
         ]
       }
     }
   }
   ```
   *(If using `nl-supermarkt` with Docker Compose SSE instead of local stdio, use `"command": "<RESOLVED_NODE_BIN>"`, `"args": ["<RESOLVED_NPM_ROOT_G>/mcp-remote/dist/proxy.js", "http://localhost:8000/sse", "--allow-http"]`.)*

---

### Step 4: Reload MCP Servers, Sync Data & Authenticate

1. **Reload MCP servers**: Remind the user to reload MCP servers in their client:
   - **Antigravity**: **Additional Options `...` > MCP Servers**
   - **Gemini CLI**: Start a new chat / session
   - **Claude Code**: Restart the Claude Code session (approve `.mcp.json` servers if prompted, and verify via `/mcp`)
   - **Claude Desktop**: Quit and reopen Claude Desktop
2. **Initial sync for `nl-supermarkt-mcp`**:
   - Docker:
     ```bash
     cd ~/.local/share/nl-supermarkt-mcp
     docker compose run --rm scheduler python3 sync_folderz.py
     docker compose run --rm scheduler python3 sync_prices.py
     ```
   - Local venv + PostgreSQL (pass explicit `DB_*` env vars so `sync_folderz.py` does not try to connect to Docker host `db`):
     ```bash
     cd ~/.local/share/nl-supermarkt-mcp
     DB_HOST=127.0.0.1 DB_PORT=5432 DB_NAME=supermarkt_db DB_USER=postgres DB_PASSWORD="" ./venv/bin/python sync_folderz.py
     DB_HOST=127.0.0.1 DB_PORT=5432 DB_NAME=supermarkt_db DB_USER=postgres DB_PASSWORD="" ./venv/bin/python sync_prices.py
     ```
3. **Besparro OAuth**: Sign in via the browser prompt on the first Besparro MCP call and set preferred local stores in Besparro to match `PREFERRED_STORES`.
4. **Optional personal-account logins** *(only if configured; interactive in user's own terminal)*:
   - `albert-heijn-mcp`: `AH_TOKENS_PATH="<RESOLVED_TOKENS_DIR>/tokens-account-1.json" albert-heijn-mcp login` (or `node "<RESOLVED_NPM_ROOT_G>/albert-heijn-mcp/dist/index.js" login` on Windows).
   - `jumbo-mcp`: `npm run login` in its repo directory, save `JUMBO_REFRESH_TOKEN`, and reload MCP servers.

---

### Step 5: Smoke Tests & Verification Questions

Once the user confirms they have reloaded MCP servers (and completed Besparro OAuth / initial sync):

1. **Run live smoke tests on each active MCP server**:
   - **`nl-supermarkt`**: Call `lijst_supermarkten` and `zoek_producten` (e.g., `query: "halfvolle melk"`). If it fails with `Connection refused` on PostgreSQL (`5432`/`5433`), start Docker Compose or the local PostgreSQL service (`brew services start postgresql@15`) and run the Step 4 sync first.
   - **`open-supermarkets`**: Note that its MCP tools (`grocery_providers`, `grocery_search`) only cover UK supermarkets (`sainsburys`, `ocado`, `tesco`). Test anonymous Albert Heijn NL via the **CLI** instead (must run outside a network-restricted sandbox—e.g. `BypassSandbox: true`—or `ah.nl` will fail with `Albert Heijn anonymous auth failed`): `supermarket search "halfvolle melk" --provider ah --limit 2 --json`.
   - **`besparro`**: Call `besparro:search_products` (e.g., `query: "halfvolle melk"`). Compare `storesApplied` in the response with `.env` `PREFERRED_STORES`; if they differ, pass `stores: [...]` explicitly in Besparro queries and report the mismatch.
   - **Optional `ah-account-*`**: Only if authenticated and requested, verify `ah_get_member_profile` and `ah_get_personal_offers` (never activate offers without explicit approval).

2. **Ask the user to explicitly confirm**:
   - **(a) Store coverage, proximity & jump threshold**: Do `PREFERRED_STORES`, `SUPERMARKET_LOCATION`, `NEARBY_STORES`, `STORE_JUMP_MIN_SAVINGS`, and Besparro `storesApplied` match where they actually shop and when an extra stop is worth it?
   - **(b) Joybuy & pantry basics**: Do `INCLUDE_JOYBUY` and `PANTRY_BASICS` reflect their pantry and specialty-item preferences?
   - **(c) Personal deals**: Would they like to paste or maintain *Mijn Bonus Box* / *Mijn PLUS* offers in gitignored `personal-deals.md`?
   - **(d) End-to-end test haul**: Offer to run a test grocery haul on one recipe from [recipes/](recipes/) to verify the long-term pantry check, 3-way load balancing, store-jump threshold, optimal shopping route, Shopping List Table deliverable, and cart links end-to-end.

---

## 3. MCP Load-Balancing & Operating Rules

Follow [rules.md](rules.md) for all recipe and grocery-haul work, optimizing for **minimum loading time** and **minimal `besparro` calls**:

- **Stage 0 — `cache/` first & prune expired**: Check `cache/deals.json` (see [cache/README.md](cache/README.md)) before querying MCPs. Discard entries where `valid_until < today`, skip re-fetching folders already in `folders_fetched`, and surface active deadlines.
- **Stage 1 — Parallel broad research on dedicated/unlimited servers**: Run broad searches and weekly folder pulls **in parallel** across `nl-supermarkt` (`bekijk_aanbiedingen`, `zoek_producten`, `vergelijk_prijzen`), dedicated store servers if enabled (e.g., `ah-account-*` via `ah_get_bonus_offers` / `ah_search_products`), and batched `open-supermarkets` CLI (`supermarket search --batch - --provider ah --json`) before touching `besparro`.
- **Stage 2 — Write back to `cache/deals.json`**: Persist newly discovered promos (folder end date) and regular prices (7-day TTL) plus `folders_fetched` so subsequent hauls reuse them.
- **Stage 3 — `besparro` last, batched once**: Reserve `besparro` for 1–2 final batched calls (`price_text_list`, `optimize_basket`, `get_cart_links`) after Stages 0–2.
- **Haul flow & deliverable**: Confirm long-term pantry items in stock first, apply `NEARBY_STORES` and `STORE_JUMP_MIN_SAVINGS` to decide store stops and optimal route, and deliver the final result using the **Shopping List Table** template in [rules.md](rules.md).
- **Personal deals**: Prefer `personal-deals.md` or user-pasted *Mijn Bonus Box* / *Mijn PLUS* overrides over automated account login unless the user explicitly configures account MCPs.

---

## 4. Secret Hygiene

- **Never print, paste, log, or commit** `.env`, `*tokens*.json`, `personal-deals.md`, `mcp_config.json`, `.mcp.json`, `DB_PASSWORD`, or `JUMBO_REFRESH_TOKEN` values into git, chat, or artifacts.
