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
2. **Check Node.js, npm, Python, & Docker**:
   - Run `node -v` and `npm -v`. **Node.js ≥ 24** is required (`mcp-remote`, `open-supermarkets`, optional `albert-heijn-mcp`).
   - Run `python3 --version` (or `py -3 --version` on Windows). **Python ≥ 3.10** is required if running `nl-supermarkt-mcp` locally without Docker.
   - Run `docker info` to check whether Docker Desktop / Docker Engine is installed and running (recommended for `nl-supermarkt-mcp` + its PostgreSQL database).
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
   - Confirm `.gitignore` excludes `.env`, `.env.*` (while allowing `!.env.template`), `*tokens*.json`, `tokens*.json.lock`, `personal-deals.md`, `mcp_config.json`, and `.mcp.json`.

---

### Step 2: Interview the User Before Editing

Ask the user these questions before creating/editing `.env` or the MCP config:

1. **Location & nearby supermarkets**:
   - What city/neighborhood should be set as `SUPERMARKET_LOCATION`?
   - Which nearby supermarkets (`PREFERRED_STORES`) do they shop at? Valid `besparro` store slugs:
     `albert-heijn`, `plus`, `jumbo`, `lidl`, `aldi`, `dirk`, `hoogvliet`, `vomar`, `dekamarkt`, `poiesz`, `spar`, `coop`, `ekoplaza`, `picnic`.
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
   - Which pantry basics do they usually keep on hand (e.g., neutral oil, olive oil, soy sauce, salt, black pepper, rice, flour, garlic, onions) so future hauls avoid redundant purchases?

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
   - **Option B — Without Docker (local Python ≥ 3.10 venv + stdio)**:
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
     - Note: `nl-supermarkt-mcp` queries PostgreSQL (`DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`). Without Docker, install/start local PostgreSQL (e.g., `brew install postgresql@15` on macOS), create `supermarkt_db`, load `docker/init.sql`, and set `DB_*` env vars in MCP config.
     - Configure `"nl-supermarkt"` via stdio using `<RESOLVED_VENV_PYTHON>` with `["-m", "src.server"]` and `PYTHONPATH` set to `<RESOLVED_NL_SUPERMARKT_DIR>`.

3. **Create or update `.env` safely**:
   - If `.env` does not exist yet, copy `.env.template` to `.env`. **Never overwrite an existing `.env` or delete existing secrets.**
   - Set `SUPERMARKET_LOCATION`, `PREFERRED_STORES`, `INCLUDE_JOYBUY`, and `PANTRY_BASICS` from Step 2.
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
           "DB_PORT": "5433",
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
   - Local venv + PostgreSQL (with `DB_*` env vars set):
     ```bash
     cd ~/.local/share/nl-supermarkt-mcp
     ./venv/bin/python sync_folderz.py
     ./venv/bin/python sync_prices.py
     ```
3. **Besparro OAuth**: Sign in via the browser prompt on the first Besparro MCP call and set preferred local stores in Besparro to match `PREFERRED_STORES`.
4. **Optional personal-account logins** *(only if configured; interactive in user's own terminal)*:
   - `albert-heijn-mcp`: `AH_TOKENS_PATH="<RESOLVED_TOKENS_DIR>/tokens-account-1.json" albert-heijn-mcp login` (or `node "<RESOLVED_NPM_ROOT_G>/albert-heijn-mcp/dist/index.js" login` on Windows).
   - `jumbo-mcp`: `npm run login` in its repo directory, save `JUMBO_REFRESH_TOKEN`, and reload MCP servers.

---

### Step 5: Smoke Tests & Verification Questions

Once the user confirms they have reloaded MCP servers (and completed Besparro OAuth / initial sync):

1. **Run live smoke tests on each active MCP server**:
   - **`nl-supermarkt`**: Call `lijst_supermarkten` and `zoek_producten` (e.g., `query: "halfvolle melk"`). If Docker/Postgres is not running yet, note that clearly.
   - **`open-supermarkets`**: Call `grocery_providers` via MCP and test anonymous NL search via CLI: `supermarket search "halfvolle melk" --provider ah --limit 2 --json`.
   - **`besparro`**: Call `besparro:search_products` (e.g., `query: "halfvolle melk"`). Compare `storesApplied` in the response with `.env` `PREFERRED_STORES`; if they differ, pass `stores: [...]` explicitly in Besparro queries and report the mismatch.
   - **Optional `ah-account-*`**: Only if authenticated and requested, verify `ah_get_member_profile` and `ah_get_personal_offers` (never activate offers without explicit approval).

2. **Ask the user to explicitly confirm**:
   - **(a) Store coverage & location**: Do `PREFERRED_STORES`, `SUPERMARKET_LOCATION`, and Besparro `storesApplied` match where they actually shop?
   - **(b) Joybuy & pantry basics**: Do `INCLUDE_JOYBUY` and `PANTRY_BASICS` reflect their pantry and specialty-item preferences?
   - **(c) Personal deals**: Would they like to paste or maintain *Mijn Bonus Box* / *Mijn PLUS* offers in gitignored `personal-deals.md`?
   - **(d) End-to-end test haul**: Offer to run a test grocery haul on one recipe from [recipes/](recipes/) to verify 3-way load balancing, unit-price optimization, and cart links end-to-end.

---

## 3. MCP Load-Balancing & Operating Rules

Follow [rules.md](rules.md) for all recipe and grocery-haul work:

- **`nl-supermarkt` (primary bulk/discovery, no rate limit)**: Use first for bulk searches, weekly folders across 12+ supermarkets/drogisterijen, price history, budget checks, and route planning.
- **`open-supermarkets` (secondary cross-check)**: Use as a fast fallback/cross-check (especially `supermarket search --provider ah --json` for anonymous live AH catalogue checks).
- **`besparro` (final basket & cart links)**: Reserve for batched `price_text_list`, `optimize_basket`, 90-day `get_price_history`, and AH/Jumbo `get_cart_links`.
- **Personal deals**: Prefer `personal-deals.md` or user-pasted *Mijn Bonus Box* / *Mijn PLUS* overrides over automated account login unless the user explicitly configures account MCPs.

---

## 4. Secret Hygiene

- **Never print, paste, log, or commit** `.env`, `*tokens*.json`, `personal-deals.md`, `mcp_config.json`, `.mcp.json`, `DB_PASSWORD`, or `JUMBO_REFRESH_TOKEN` values into git, chat, or artifacts.
