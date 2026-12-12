# Grocery Haul & Recipe Project Rules

This document defines the directory layout, formatting rules, and templates for this project so users and agents can immediately follow a consistent structure.

## Directory Structure

```text
.
├── AGENTS.md       # Agent setup & verification runbook (see GEMINI.md / CLAUDE.md)
├── GEMINI.md       # Imports @AGENTS.md for Gemini CLI discovery
├── CLAUDE.md       # Imports @AGENTS.md for Claude Code discovery
├── rules.md        # Project structure, formatting rules, and templates
├── favorites.md      # Index page linking to favorite recipes in recipes/
├── personal-deals.md # Optional local personal offers / Bonus Box overrides (gitignored)
├── cache/            # Ephemeral local deal/price cache (contents gitignored; see cache/README.md)
├── recipes/          # Individual metric recipe Markdown files (kebab-case.md)
└── .env.template     # Template for location, nearby stores, jump threshold, & optional tokens
```

## Core Rules

- **Strict Metric Units**: Every measurement in recipes must use metric units (`g`, `kg`, `ml`, `l`, `cm`, `°C`, `min`, `h`). Do not use imperial units (`oz`, `lb`, `°F`) or informal volume spoons/cups (`tbsp`, `tsp`, `cup`); convert liquids and spices to `ml` or `g` (e.g., `15 ml` instead of `1 tbsp`, `5 ml` instead of `1 tsp`). For whole produce or eggs, include weight in `g` alongside count where helpful (e.g., `150 g yellow onion (1 medium)`).
- **Bullet-Point Format**: Both `[ingredients total]` (`## Ingredients Total`) and `[cooking method]` (`## Cooking Method`) must be formatted strictly as Markdown bullet lists (`- `). Do not use numbered lists in the cooking method.
- **File Naming**: Save each recipe as a lowercase kebab-case Markdown file inside `recipes/` (for example, `recipes/hong-shao-rou.md`).
- **Favorites Index (`favorites.md`)**: `favorites.md` is strictly an indexing page. Only list links to the corresponding `.md` files in `recipes/`—do not duplicate ingredient lists or instructions there.
- **Authenticity & Achievability**: Recipes should be as authentic as possible in ingredients and technique, while remaining achievable using groceries bought from Dutch supermarkets. Where a niche authentic ingredient isn't stocked at a standard Dutch supermarket, note a practical supermarket fallback alongside the authentic item.
- **Grocery Pricing & Pantry Sourcing**: Read `SUPERMARKET_LOCATION`, `PREFERRED_STORES`, `NEARBY_STORES`, `STORE_JUMP_MIN_SAVINGS`, `INCLUDE_JOYBUY`, and `PANTRY_BASICS` from `.env` when configured (falling back to **Almere Poort**, `albert-heijn,plus`, `€2.00` jump threshold, and Joybuy enabled if `.env` is not set), and optimize by pack size and unit price (`€/kg`, `€/l`, `€/stuk`). Always apply `.env` store/location overrides explicitly when querying MCP servers. When `INCLUDE_JOYBUY` is enabled, **Joybuy** may also be included for shelf-stable and specialty **pantry items** (e.g., sauces, spices, rice wines, rock sugar, oils, dry goods).
- **Long-Term Pantry Item Pre-Check (Prompt Before Route Calculation)**:
  - Before finalizing a basket, applying store-jump logic, or calculating an optimal shopping route, scan all recipe ingredients for **long-term / shelf-stable items** (e.g., spices, dried herbs, cooking oils, vinegars, soy/fish/oyster sauces, salt, pepper, sugar, rock sugar, flour, cornstarch, rice, dry pasta, stock cubes, condiments).
  - Unless the user already stated what they have on hand in the current request, **prompt the user first** with a brief checklist of those long-term items (both any matching `PANTRY_BASICS` and other long-term items required by the recipe) asking which ones are **already in stock at home**.
  - Exclude confirmed-in-stock items before optimizing stores and routes so the user never gets sent to an extra store (or Joybuy) for something already in the cupboard, and offer to save newly confirmed staples into `.env` `PANTRY_BASICS`.
- **Close-By Stores, Store-Jump Threshold & Optimal Route**:
  - Prioritize stores in `.env` `NEARBY_STORES` and `PREFERRED_STORES` (if `NEARBY_STORES` is empty, check close-by branches via `nl-supermarkt:vind_winkels` for `SUPERMARKET_LOCATION` or ask the user which branches are closest).
  - Apply `.env` `STORE_JUMP_MIN_SAVINGS` (default `€2.00` if unset): compare the cost of consolidating items into the user's closest/primary store(s) against adding an extra store stop. **Only recommend "jumping" to an additional store if the net savings from that extra stop meet or exceed `STORE_JUMP_MIN_SAVINGS`** (unless a required item is unavailable at the closer store). When savings are below `STORE_JUMP_MIN_SAVINGS`, consolidate those items into the primary/closest store and note the skipped jump and minor price difference.
  - Calculate the **optimal shopping route** across the surviving stops using `NEARBY_STORES` proximity and `nl-supermarkt:plan_winkelroute` (when `nl-supermarkt` is available), ordering stops cleanly (shortest practical loop from `SUPERMARKET_LOCATION`, keeping chilled/frozen items toward the end when practical).
- **Mandatory Shopping List Table Deliverable**:
  - Every grocery haul **must** conclude with the standardized **Shopping List Table** deliverable (see [Grocery Haul Shopping List Deliverable](#grocery-haul-shopping-list-deliverable)), grouped/sorted by **optimal route stop** so the user can immediately see **where to go for what products**, followed by the route/store totals, skipped jumps (`< STORE_JUMP_MIN_SAVINGS`), confirmed-in-stock pantry items omitted, and cart links.
- **Minimum-Latency MCP Workload Division & Local Cache (`cache/`)**:
  Optimize every grocery haul or deal-research task for **minimum loading time** and **minimal `besparro` calls** by strictly following this 4-stage order:
  - **Stage 0 — `cache/` First (0 network latency)**:
    - Read `cache/deals.json` (per [cache/README.md](cache/README.md)) before calling any MCP server.
    - Prune expired entries (`valid_until < today`) from `deals` and `folders_fetched`.
    - Reuse all valid cached deals for `.env` `PREFERRED_STORES` and note their `valid_until` deadline. Only query external servers for uncached items or expired folders.
  - **Stage 1 — Broad Research in Parallel on Dedicated / Unlimited Servers**:
    - Never use `besparro` for broad discovery or item-by-item searching when a dedicated or unlimited server can answer it. Run Stage 1 calls **in parallel** across the right specialized servers:
      - **`nl-supermarkt` (primary bulk/discovery, no rate limit)**: Pull weekly folders (`bekijk_aanbiedingen`) for stores not yet in `folders_fetched`, and run parallel product/price comparisons (`zoek_producten`, `vergelijk_prijzen`), price history (`prijshistorie`, `wacht_met_kopen`), and store/route checks (`vind_winkels`, `plan_winkelroute`). *(Requires its PostgreSQL server—Docker Compose or local `postgresql@15`—to be running and synced; if it returns `Connection refused`, offer to start/initialize it per [AGENTS.md](AGENTS.md) and fall back to `supermarket` CLI + `besparro`.)*
      - **Dedicated store servers (when configured & authenticated, e.g., `ah-account-*`, `jumbo`)**: Only use these if the user has actively logged in. For Albert Heijn–specific broad research when logged in (`ah_search_products`, `ah_get_bonus_offers`, `ah_get_bonus_group_products`, `ah_get_personal_offers`), query the dedicated AH server directly in parallel instead of routing broad AH discovery through `besparro`. Never call `ah_activate_personal_offer` without explicit approval.
      - **`open-supermarkets` `supermarket` CLI (anonymous live AH NL — no login needed)**: **Do NOT use `open-supermarkets` MCP tools (`grocery_search`, `grocery_search_batch`) for Dutch groceries**, because its MCP schema only supports UK providers (`sainsburys`, `ocado`, `tesco`). Instead, use its bundled **`supermarket` CLI** for anonymous live Albert Heijn NL searches with **no account required**, batching multiple ingredients in **one** command (`printf 'item1\nitem2\n' | supermarket search --batch - --provider ah --json`). **Important:** run `supermarket` CLI outside any network-blocking sandbox (`BypassSandbox: true` when applicable), because blocked outbound HTTPS makes it report `Albert Heijn anonymous auth failed`.
  - **Stage 2 — Write Back to `cache/deals.json`**:
    - Immediately save newly found active promos (with folder `valid_until`) and regular shelf prices (with a 7-day TTL `valid_until`) plus `folders_fetched.<store>` into `cache/deals.json` so subsequent hauls reuse them.
  - **Stage 3 — `besparro` Last, Batched Once (Final Basket & Cart Links)**:
    - Only after Stages 0–2 have resolved deals and product matches, make **1–2 batched `besparro` calls** at the end: `price_text_list` / `optimize_basket` (for remaining unpriced items, cross-store optimization, or 90-day `get_price_history`), and `get_cart_links` when AH/Jumbo checkout links are needed.
    - Whenever `storesApplied` differs from `.env` `PREFERRED_STORES`, pass `stores: [...]` explicitly. Cache any new `besparro` prices/deals back into `cache/deals.json`.
- **Personal Deals Without ToS Risk**:
  - Check optional gitignored `personal-deals.md` (or ask the user to paste/browser-check current *Mijn Bonus Box* / *Mijn PLUS* personal offers) and apply those discounts as overrides on top of public prices before finalizing the haul.
  - Personal account MCPs (`ah-account-*`, `jumbo`) are strictly optional and unauthenticated by default due to retailer Terms of Service considerations; only query them if the user has explicitly configured and authenticated them, and never call `ah_activate_personal_offer` without explicit confirmation. Tag any deal won via a specific Bonus card (`ah-account-1`, `ah-account-2`, or `personal-deals.md`) in the checkout summary.

---

## Templates

### Recipe Template (`recipes/<recipe-name>.md`)

```markdown
# <Recipe Name>

*Servings: <number>*

## Ingredients Total

- <metric quantity> <ingredient>
- <metric quantity> <ingredient>

## Cooking Method

- <Step written as a bullet point using metric quantities, temperatures (°C), and times (min / h)>
- <Next step as a bullet point>
```

### Favorites Index Template (`favorites.md`)

```markdown
# Favorite Recipes

- [<Recipe Name>](recipes/<recipe-name>.md)
```

### Grocery Haul Shopping List Deliverable

Every grocery haul must output this structured table ordered by **optimal route stop**, followed by the route and totals summary:

```markdown
## Shopping List (Optimal Route Order)

| Stop | Store (Branch / Proximity) | Product & Pack Size | Qty Needed | Price (Unit Price) | Promo / Valid Until / Card | Notes |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Albert Heijn (Almere Poort · 3 min walk) | AH Halfvolle melk (1 l) | 1× (recipe: 500 ml) | €1.19 (€1.19/l) | Bonus 25% · valid until 2026-12-13 | — |
| 2 | PLUS (Almere Poort · 5 min walk) | PLUS Verse Koriander (15 g) | 1× (15 g) | €1.49 (€99.33/kg) | — | Consolidated (+€0.20 vs. Lidl; below €2.00 jump) |

### Route & Haul Summary
- **Optimal Route**: Stop 1: `<Store 1>` → Stop 2: `<Store 2>` *(via `NEARBY_STORES` / `plan_winkelroute`)*
- **Store Subtotals & Grand Total**: `<Store 1>: €XX.XX` · `<Store 2>: €XX.XX` · **Total: €XX.XX** *(est. €X.XX saved vs. single-store baseline)*
- **Skipped Store Jumps (`< STORE_JUMP_MIN_SAVINGS`)**: `<Store>`: would save €X.XX (below €X.XX threshold) → consolidated into `<Primary Store>` *(or "None")*
- **Already In Stock (Skipped)**: `<Confirmed long-term pantry items excluded>` *(or "None")*
- **Cart Links**: `<besparro get_cart_links URLs when applicable>`
```
