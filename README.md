# Dutch Supermarket Grocery Haul & Recipe Workflow

A metric recipe collection paired with an AI-assisted Dutch grocery haul workflow. Instead of burning rate limits on one API or risking retailer accounts, it uses **3-way non-account MCP load balancing** to find weekly folder deals, compare unit prices (`€/kg`, `€/l`, `€/stuk`), optimize your basket across local supermarkets, and generate checkout cart links.

---

## Quick Start (Agent-Guided)

1. **Clone this repository** and open the folder in **Antigravity**, **Gemini CLI**, or **Claude Code** (picked up automatically via [AGENTS.md](AGENTS.md), [GEMINI.md](GEMINI.md), and [CLAUDE.md](CLAUDE.md)).
2. **Ask your agent:**
   > *"Make sure this will work for me."*
3. The agent will run the 5-step onboarding runbook in [AGENTS.md](AGENTS.md):
   - **Pre-flight checks**: Checks your OS (macOS, Linux, or Windows), Node.js (≥ 24), Python (≥ 3.10), Docker, existing MCP config, and `.gitignore`.
   - **Quick interview**: Asks your city/neighborhood (`SUPERMARKET_LOCATION`), supermarkets (`PREFERRED_STORES`), close-by store branches (`NEARBY_STORES`), minimum savings to justify an extra store stop (`STORE_JUMP_MIN_SAVINGS`), whether to include **Joybuy** for shelf-stable pantry items (`INCLUDE_JOYBUY`), which MCP servers you want, and what pantry staples you already keep in stock (`PANTRY_BASICS`).
   - **Install & configure**: Installs the chosen MCP servers using your machine's real paths, creates your local `.env` from [`.env.template`](.env.template), and updates your MCP client config (`~/.gemini/config/mcp_config.json`, `~/.gemini/settings.json`, `~/.claude.json` / `.mcp.json`, or Claude Desktop's `claude_desktop_config.json`).
   - **Reload & sync**: Guides you through reloading MCP servers, signing into Besparro OAuth, and syncing `nl-supermarkt-mcp`.
   - **Smoke tests**: Verifies every active MCP server, checks store coverage against `.env`, and offers a test haul on a recipe from [`recipes/`](recipes/).

---

## How the 3-Way MCP Workflow Works

The rules in [rules.md](rules.md) optimize for **minimum loading time** and minimal `besparro` calls: agents check local `cache/deals.json` first (discarding entries past `valid_until`), run broad research **in parallel** across dedicated/unlimited servers (`nl-supermarkt`, optional `ah-account-*`, and batched `open-supermarkets` CLI), write active deals back to `cache/`, and hit `besparro` only once at the end in a batched pass:

| Role | Server / Tool | What It Handles |
| :--- | :--- | :--- |
| **1. Primary bulk & discovery** *(no rate limit)* | **`nl-supermarkt`** (`Samvox1/nl-supermarkt-mcp`) | Bulk product searches (`zoek_producten`, `vergelijk_prijzen`), weekly folder deals across 12+ Dutch supermarkets & drogisterijen (`bekijk_aanbiedingen`), price history & buy/wait advice (`prijshistorie`, `wacht_met_kopen`), budget checks, and store/route planning (`vind_winkels`, `plan_winkelroute`). |
| **2. Secondary cross-check** *(anonymous / batched)* | **`open-supermarkets`** (`abracadabra50/open-supermarkets`) | Fast fallback when `nl-supermarkt` misses an item or isn't synced yet, plus batched anonymous live Albert Heijn catalog lookups via CLI (`supermarket search --batch - --provider ah --json`) with no account needed. |
| **3. Final basket & cart links** *(rate-limited, batched last)* | **`besparro`** (`api.besparro.com/mcp`) | Final batched pricing (`price_text_list`), multi-store basket optimization (`optimize_basket`), 90-day price history cross-checks (`get_price_history`), and AH/Jumbo cart links (`get_cart_links`). |

### Personal Deals Without Terms-of-Service Risk

You do **not** need to connect personal Albert Heijn or Jumbo accounts. To factor in *Mijn Bonus Box* or *Mijn PLUS* offers safely:
- Paste your active weekly offers into chat, or save them in a local **`personal-deals.md`** file (gitignored).
- Your agent applies those overrides on top of public supermarket prices before finalizing your basket.
- Optional personal-account MCPs (`albert-heijn-mcp`, `jumbo-mcp`) remain opt-in only—see [AGENTS.md](AGENTS.md) for setup and ToS notes.

---

## Manual Setup Overview

If you prefer to set up the MCP workflow yourself before running an agent session, follow the full cross-platform commands in [AGENTS.md](AGENTS.md). In summary:

1. **Prerequisites**:
   - **Node.js ≥ 24** (`mcp-remote` and `open-supermarkets`)
   - **Docker Desktop / Docker Engine** *(recommended for `nl-supermarkt-mcp` + PostgreSQL)*, **or** **Python ≥ 3.10 + local PostgreSQL**
2. **Install global npm tools**:
   ```bash
   npm install -g mcp-remote open-supermarkets
   ```
3. **Install `Samvox1/nl-supermarkt-mcp`**:
   - Clone `https://github.com/Samvox1/nl-supermarkt-mcp.git` into `~/.local/share/nl-supermarkt-mcp` (Windows: `%USERPROFILE%\.local\share\nl-supermarkt-mcp`).
   - **With Docker**: Run `docker compose up -d`, then run the initial sync (`docker compose run --rm scheduler python3 sync_folderz.py` and `sync_prices.py`).
   - **Without Docker**: Create a Python ≥ 3.10 `venv`, install `"mcp>=1.0.0,<2.0.0"` and its runtime deps, initialize a local PostgreSQL database with `docker/init.sql`, and configure stdio (`-m src.server`).
4. **Create `.env`**:
   ```bash
   cp .env.template .env
   ```
   Fill in `SUPERMARKET_LOCATION`, `PREFERRED_STORES`, `NEARBY_STORES`, `STORE_JUMP_MIN_SAVINGS`, `INCLUDE_JOYBUY`, and `PANTRY_BASICS`.
5. **Configure your MCP client**:
   - Add `"nl-supermarkt"`, `"open-supermarkets"`, and `"besparro"` using your resolved absolute paths to `~/.gemini/config/mcp_config.json` (Antigravity), `~/.gemini/settings.json` (Gemini CLI), `~/.claude.json` or `.mcp.json` (Claude Code), or `claude_desktop_config.json` (Claude Desktop). See [AGENTS.md § Step 3](AGENTS.md#step-3-install--configure) for exact JSON templates and OS paths.
6. **Reload & verify**:
   - Reload MCP servers in your client, sign in to Besparro via OAuth on first call, and ask the agent to run a test grocery haul for any recipe in [`recipes/`](recipes/).

---

## Repository Structure

```text
.
├── README.md          # Project overview & MCP workflow guide (this file)
├── AGENTS.md          # Complete 5-step setup & verification runbook (macOS/Linux/Windows)
├── GEMINI.md          # 1-line @AGENTS.md import for Gemini CLI discovery
├── CLAUDE.md          # 1-line @AGENTS.md import for Claude Code discovery
├── rules.md           # Metric recipe rules, templates, & 3-way MCP load balancing
├── favorites.md       # Index of favorite recipes
├── cache/             # Local deal/price cache with expiry deadlines (contents gitignored)
├── recipes/           # Metric Dutch-supermarket-ready recipes (kebab-case.md)
├── .env.template      # Safe template for location, stores, & optional settings
└── .gitignore         # Excludes .env, personal-deals.md, mcp_config.json, .mcp.json, tokens, & SSH keys
```

### Recipe Conventions & Adding Recipes

Just tell your agent what you want to add—for example:
> *"add paella recipe"*

By default, the agent chooses the **most traditional, authentic version** of the dish (unless you specify a variation) and writes it to `recipes/<kebab-case>.md` following [rules.md](rules.md):
- **Strict metric units** (`g`, `kg`, `ml`, `l`, `cm`, `°C`, `min`, `h`)—no cups, tablespoons, or imperial units.
- **Bullet-point format** for both `## Ingredients Total` and `## Cooking Method`.
- **Dutch supermarket achievability** with practical local fallbacks for niche specialty ingredients.
- **Favorites index**: Ask to favorite a recipe (or add it yourself) to link it from [favorites.md](favorites.md).

Once a recipe is saved, you can ask for a haul anytime (e.g., *"price paella for 4 people this week"*). The agent will confirm which long-term pantry items (spices, oils, sauces, etc.) you already have in stock, apply your `.env` close-by stores and `STORE_JUMP_MIN_SAVINGS` threshold, run 3-way MCP load balancing, calculate an optimal shopping route, and deliver a structured **Shopping List Table** grouped by store stop.

### Secret Hygiene

Never commit `.env`, `personal-deals.md`, `mcp_config.json`, `.mcp.json`, `*tokens*.json`, or SSH keys (`*.key`, `*.pem`, `*.pub`, `id_*`). Keep SSH keys in `~/.ssh/` rather than inside the repository directory.
