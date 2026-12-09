# Agent Setup & Verification Runbook (`AGENTS.md`)

Welcome! When someone clones this repository on **macOS, Linux, or Windows** and asks *"make sure this will work for me"* (or asks to set up the project), follow the 5-step runbook below in order.

> **Read [rules.md](rules.md) before creating or editing recipes or running grocery hauls.**

---

## 1. Repository Layout

```text
.
├── AGENTS.md          # Setup runbook, MCP rules, & secret hygiene (this file)
├── GEMINI.md          # Imports @AGENTS.md for Gemini CLI auto-discovery
├── rules.md           # Recipe templates, metric/bullet rules, & store/MCP rules
├── favorites.md       # Index page linking to favorite recipes in recipes/
├── recipes/           # Individual metric recipe Markdown files (kebab-case.md)
├── .env.template      # Safe template of environment variables & token paths
├── .env               # Local-only config & secrets (gitignored — NEVER commit)
└── .gitignore         # Excludes .env, *tokens*.json, mcp_config.json, & local files
```

---

## 2. Setup & Verification Runbook

### Step 1: Pre-flight Checks

Run read-only environment checks before changing anything:

1. **Detect OS**:
   - macOS / Linux: `uname -s` (`Darwin` or `Linux`)
   - Windows (PowerShell): `$PSVersionTable.OS` or `[System.Environment]::OSVersion`
2. **Check Node.js & npm versions**:
   - Run `node -v` and `npm -v`.
   - **Requirement:** `node` must be **v24 or higher** (required by `albert-heijn-mcp` and `mcp-remote`). If missing or `< 24`, help the user install Node.js ≥ 24 LTS first.
3. **Resolve real binary & global package paths** *(never hardcode `/opt/homebrew/...` or `/usr/local/...`)*:
   - macOS / Linux: `which node` (or `command -v node`) and `npm root -g`
   - Windows (PowerShell): `(Get-Command node).Source` and `npm root -g`
4. **Inspect MCP client configuration**:
   - **Antigravity**: `~/.gemini/config/mcp_config.json` (Windows: `%USERPROFILE%\.gemini\config\mcp_config.json`)
   - **Gemini CLI**: `~/.gemini/settings.json` (`"mcpServers"` object; Windows: `%USERPROFILE%\.gemini\settings.json`)
   - Note: A terminal sandbox may block shell access to `~/.gemini/`. If so, use file tools if permitted or ask the user to view/edit their MCP config directly.
   - Check which MCP servers already exist (`besparro`, `ah-account-1`, `ah-account-2`, `jumbo`, or others) and whether their configured paths match the resolved `node` and `npm root -g` paths.
5. **Check `.env` vs `.env.template`**:
   - Check whether `.env` exists and which variable names are present—**never print or paste secret values** (such as `JUMBO_REFRESH_TOKEN`) into chat.
6. **Verify `.gitignore`**:
   - Confirm `.gitignore` excludes `.env`, `.env.*` (while allowing `!.env.template`), `*tokens*.json`, `tokens*.json.lock`, and `mcp_config.json`.

---

### Step 2: Interview the User Before Editing

Ask the user these questions before creating/editing `.env` or the MCP config:

1. **Location & nearby supermarkets**:
   - What city/neighborhood should be set as `SUPERMARKET_LOCATION`?
   - Which nearby supermarkets (`PREFERRED_STORES`) do they shop at? Valid `besparro` store slugs:
     `albert-heijn`, `plus`, `jumbo`, `lidl`, `aldi`, `dirk`, `hoogvliet`, `vomar`, `dekamarkt`, `poiesz`, `spar`, `coop`, `ekoplaza`, `picnic`.
2. **Joybuy for specialty pantry items**:
   - Should **Joybuy** (`INCLUDE_JOYBUY="true"` / `"false"`) be included as a store option for shelf-stable and specialty pantry items (sauces, spices, rice wines, rock sugar, oils, dry goods)?
3. **Personal Albert Heijn Bonus accounts (`albert-heijn-mcp`)**:
   - Do they want **0, 1, or 2** personal AH accounts configured (`ah-account-1`, plus optional `ah-account-2` for a household partner's Bonus card and Mijn Bonus Box)?
4. **Optional personal Jumbo MCP (`Robert-SD/jumbo-mcp`)**:
   - Besparro already provides public Jumbo prices, promos, and cart links. Ask if they also want personal Jumbo integration (Jumbo Extra's points, digital receipts/*kassabonnen*, Jumbo lists).
5. **Pantry basics in stock**:
   - Which pantry basics do they usually keep on hand (e.g., neutral oil, olive oil, soy sauce, salt, black pepper, rice, flour, garlic, onions) so future hauls avoid redundant purchases?

---

### Step 3: Install & Configure

1. **Install missing global npm packages** (skip any package already installed under `npm root -g`):
   - **Besparro remote proxy (required):**
     ```bash
     npm install -g mcp-remote
     ```
   - **Albert Heijn MCP (only if 1 or 2 AH accounts were requested):**
     ```bash
     npm install -g albert-heijn-mcp
     ```
   - **Optional Jumbo MCP (only if requested; requires Node.js ≥ 20 & git):**
     - macOS / Linux:
       ```bash
       git clone https://github.com/Robert-SD/jumbo-mcp.git "$HOME/.local/share/jumbo-mcp"
       cd "$HOME/.local/share/jumbo-mcp" && npm install && npm run build
       ```
     - Windows (PowerShell):
       ```powershell
       git clone https://github.com/Robert-SD/jumbo-mcp.git "$env:USERPROFILE\.local\share\jumbo-mcp"
       cd "$env:USERPROFILE\.local\share\jumbo-mcp"; npm install; npm run build
       ```
   - Verify the installed entrypoints exist before writing config: `<RESOLVED_NPM_ROOT_G>/mcp-remote/dist/proxy.js` and (if installed) `<RESOLVED_NPM_ROOT_G>/albert-heijn-mcp/dist/index.js`.

2. **Create or update `.env` safely**:
   - If `.env` does not exist yet, copy `.env.template` to `.env`. **Never overwrite an existing `.env` or delete existing secrets.**
   - Set `SUPERMARKET_LOCATION`, `PREFERRED_STORES`, `INCLUDE_JOYBUY`, and `PANTRY_BASICS` from Step 2.
   - Set `AH_ACCOUNT_1_TOKENS_PATH` (and `AH_ACCOUNT_2_TOKENS_PATH` if 2 accounts) using the OS-appropriate default path:
     - **macOS:** `$HOME/Library/Application Support/albert-heijn-mcp/tokens-account-<N>.json`
     - **Linux:** `$HOME/.config/albert-heijn-mcp/tokens-account-<N>.json`
     - **Windows:** `%APPDATA%\albert-heijn-mcp\tokens-account-<N>.json`

3. **Update MCP config using resolved OS paths**:
   - Update the user's client config (create parent directories and `{"mcpServers": {}}` if the file does not exist yet, while preserving any unrelated existing servers):
     - **Antigravity**: `~/.gemini/config/mcp_config.json` (Windows: `%USERPROFILE%\.gemini\config\mcp_config.json`)
     - **Gemini CLI**: `~/.gemini/settings.json` (merge under `"mcpServers"`, or use `gemini mcp add`)
   - Use **resolved absolute paths** from Step 1 (expand `$HOME`, `%USERPROFILE%`, `%APPDATA%`, and `npm root -g`—do not leave shell variables or `/opt/homebrew/...` placeholders inside JSON). On Windows, use forward slashes (`C:/...`) or escaped backslashes (`C:\\...`) so JSON stays valid.
   - Only add `"ah-account-1"` if ≥ 1 AH account was requested, `"ah-account-2"` if 2 AH accounts were requested, and `"jumbo"` if personal Jumbo MCP was requested.
   - If sandbox restrictions block writing outside the workspace, print the exact ready-to-paste JSON block with resolved paths and guide the user to save it via **Additional Options `...` > MCP Servers** (or their editor).

   Reference `mcpServers` structure (replace `<RESOLVED_...>` with actual paths from Step 1):

   ```json
   {
     "mcpServers": {
       "besparro": {
         "command": "<RESOLVED_NODE_BIN>",
         "args": [
           "<RESOLVED_NPM_ROOT_G>/mcp-remote/dist/proxy.js",
           "https://api.besparro.com/mcp"
         ]
       },
       "ah-account-1": {
         "command": "<RESOLVED_NODE_BIN>",
         "args": [
           "<RESOLVED_NPM_ROOT_G>/albert-heijn-mcp/dist/index.js"
         ],
         "env": {
           "AH_TOKENS_PATH": "<RESOLVED_TOKENS_DIR>/tokens-account-1.json"
         }
       },
       "ah-account-2": {
         "command": "<RESOLVED_NODE_BIN>",
         "args": [
           "<RESOLVED_NPM_ROOT_G>/albert-heijn-mcp/dist/index.js"
         ],
         "env": {
           "AH_TOKENS_PATH": "<RESOLVED_TOKENS_DIR>/tokens-account-2.json"
         }
       },
       "jumbo": {
         "command": "<RESOLVED_NODE_BIN>",
         "args": [
           "<RESOLVED_JUMBO_MCP_DIR>/dist/index.js"
         ],
         "env": {
           "JUMBO_REFRESH_TOKEN": "<YOUR_JUMBO_REFRESH_TOKEN>"
         }
       }
     }
   }
   ```

---

### Step 4: Reload MCP Servers & Log In

1. **Reload MCP servers**: Remind the user to reload MCP servers in Antigravity (**Additional Options `...` > MCP Servers**) or start a new chat / Gemini CLI session so the new config entries load.
2. **One-time logins** *(interactive—have the user run these in their own terminal rather than running them inside a non-interactive tool call)*:
   - **Besparro**: Sign in via the OAuth/browser prompt on the first Besparro MCP call and set preferred local stores in their Besparro account to match `PREFERRED_STORES`.
   - **Albert Heijn (`albert-heijn-mcp`)**: Run once per configured account (opens a browser login window, or prints a link/code prompt if no Chromium browser is detected; `albert-heijn-mcp` creates parent folders and auto-rotates OAuth tokens at `AH_TOKENS_PATH`). Using `node "<RESOLVED_NPM_ROOT_G>/albert-heijn-mcp/dist/index.js" login` also works if global npm binaries aren't in `PATH` or PowerShell blocks `.ps1` shims:
     - macOS / Linux (`bash` / `zsh`):
       ```bash
       # Account 1
       AH_TOKENS_PATH="<RESOLVED_TOKENS_DIR>/tokens-account-1.json" albert-heijn-mcp login

       # Account 2 (only if configured)
       AH_TOKENS_PATH="<RESOLVED_TOKENS_DIR>/tokens-account-2.json" albert-heijn-mcp login
       ```
     - Windows (PowerShell):
       ```powershell
       # Account 1
       $env:AH_TOKENS_PATH="<RESOLVED_TOKENS_DIR>\tokens-account-1.json"; node "<RESOLVED_NPM_ROOT_G>/albert-heijn-mcp/dist/index.js" login

       # Account 2 (only if configured)
       $env:AH_TOKENS_PATH="<RESOLVED_TOKENS_DIR>\tokens-account-2.json"; node "<RESOLVED_NPM_ROOT_G>/albert-heijn-mcp/dist/index.js" login
       Remove-Item Env:AH_TOKENS_PATH
       ```
   - **Optional Jumbo MCP**: Run `npm run login` in the cloned `jumbo-mcp` directory, save `JUMBO_REFRESH_TOKEN` into `.env` and the MCP config, then reload MCP servers again.

---

### Step 5: Smoke Test & Confirmation Questions

Once the user confirms they have logged in and reloaded MCP servers:

1. **Run live smoke tests**:
   - For each configured AH account (`ah-account-1`, and `ah-account-2` if present):
     - Call `ah_get_member_profile`
     - Call `ah_get_personal_offers`
   - For Besparro:
     - Call `besparro:search_products` (e.g., `query: "halfvolle melk"`).
     - Compare `storesApplied` in the response with `.env` `PREFERRED_STORES`. If they differ, pass `stores: [...]` explicitly in Besparro queries and note the mismatch to the user.

2. **Ask the user to explicitly confirm all four items**:
   - **(a) AH account verification**: Do the returned AH member name(s) and last 4 Bonus card digits (`bonus_card_number`) match their card(s)?
   - **(b) Store & Joybuy settings**: Do `storesApplied` (or explicit `PREFERRED_STORES`) and `INCLUDE_JOYBUY` match where they actually shop?
   - **(c) Personal Bonus Box offers**: List the `available` offers from `ah_get_personal_offers` and ask which ones they want activated. **Never call `ah_activate_personal_offer` without explicit user confirmation** (weekly activations are limited and irreversible).
   - **(d) End-to-end test haul**: Offer to run a test grocery haul on one recipe from [recipes/](recipes/) to verify pricing, unit-price optimization, and list/cart output end-to-end.

---

## 3. MCP Load-Balancing & Operating Rules

Follow [rules.md](rules.md) for all recipe and grocery-haul work. In summary:

- **Albert Heijn (`ah-account-*`)**: Use configured `ah-account-1` (and `ah-account-2` if configured) for all AH searches (`ah_search_products`), weekly Bonus offers (`ah_get_bonus_offers`), and personal Mijn Bonus Box offers (`ah_get_personal_offers`), offloading AH queries from Besparro. Tag items won via a personal Bonus Box with **`ah-account-1`** or **`ah-account-2`** for checkout. If no AH MCP server is configured, fall back to `besparro`.
- **Besparro (`besparro`)**: Use Besparro for non-AH stores in `PREFERRED_STORES` (passing `stores` explicitly if `storesApplied` differs), 90-day price history (`get_price_history`), batched basket pricing (`price_text_list` / `optimize_basket`), and cart-link generation (`get_cart_links`).
- **Optional Jumbo (`jumbo`)**: If configured, use for personal Jumbo Extra's points, digital receipts, and Jumbo lists; keep public Jumbo price comparisons in Besparro.

---

## 4. Secret Hygiene

- **Never print, paste, log, or commit** `.env`, `*tokens*.json`, `mcp_config.json`, or `JUMBO_REFRESH_TOKEN` contents into git, chat, or artifacts.
- `albert-heijn-mcp` automatically refreshes and rotates `refresh_token` inside `AH_TOKENS_PATH`. Always reference `AH_TOKENS_PATH` in MCP config rather than copying static tokens into git or `.env`.
