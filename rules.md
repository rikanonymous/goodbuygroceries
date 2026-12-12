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
├── recipes/          # Individual metric recipe Markdown files (kebab-case.md)
└── .env.template     # Template for SUPERMARKET_LOCATION, PREFERRED_STORES, & optional tokens
```

## Core Rules

- **Strict Metric Units**: Every measurement in recipes must use metric units (`g`, `kg`, `ml`, `l`, `cm`, `°C`, `min`, `h`). Do not use imperial units (`oz`, `lb`, `°F`) or informal volume spoons/cups (`tbsp`, `tsp`, `cup`); convert liquids and spices to `ml` or `g` (e.g., `15 ml` instead of `1 tbsp`, `5 ml` instead of `1 tsp`). For whole produce or eggs, include weight in `g` alongside count where helpful (e.g., `150 g yellow onion (1 medium)`).
- **Bullet-Point Format**: Both `[ingredients total]` (`## Ingredients Total`) and `[cooking method]` (`## Cooking Method`) must be formatted strictly as Markdown bullet lists (`- `). Do not use numbered lists in the cooking method.
- **File Naming**: Save each recipe as a lowercase kebab-case Markdown file inside `recipes/` (for example, `recipes/hong-shao-rou.md`).
- **Favorites Index (`favorites.md`)**: `favorites.md` is strictly an indexing page. Only list links to the corresponding `.md` files in `recipes/`—do not duplicate ingredient lists or instructions there.
- **Authenticity & Achievability**: Recipes should be as authentic as possible in ingredients and technique, while remaining achievable using groceries bought from Dutch supermarkets. Where a niche authentic ingredient isn't stocked at a standard Dutch supermarket, note a practical supermarket fallback alongside the authentic item.
- **Grocery Pricing & Pantry Sourcing**: Read `SUPERMARKET_LOCATION`, `PREFERRED_STORES`, `INCLUDE_JOYBUY`, and `PANTRY_BASICS` from `.env` when configured (falling back to **Almere Poort**, `albert-heijn,plus`, and Joybuy enabled if `.env` is not set), and optimize by pack size and unit price (`€/kg`, `€/l`, `€/stuk`). Always apply `.env` store/location overrides explicitly when querying MCP servers. When `INCLUDE_JOYBUY` is enabled, **Joybuy** may also be included for shelf-stable and specialty **pantry items** (e.g., sauces, spices, rice wines, rock sugar, oils, dry goods). Skip or confirm items listed in `PANTRY_BASICS` so the user doesn't buy duplicates already in stock.
- **3-Way Non-Account MCP Load-Balancing**:
  - **`nl-supermarkt` (primary bulk/discovery server, no rate limit)**: Use first for bulk product searches (`zoek_producten`, `vergelijk_prijzen`), weekly folder deals across 12+ Dutch supermarkets and drogisterijen (`bekijk_aanbiedingen`, `lijst_supermarkten`, `lijst_drogisten`), price history & buy-or-wait checks (`prijshistorie`, `wacht_met_kopen`), budget checks (`budget_check`, `bespaar_tips`), and store/route planning (`vind_winkels`, `plan_winkelroute`). *(Requires its local PostgreSQL database to be running and synced.)*
  - **`open-supermarkets` (secondary cross-check)**: Use as a fast fallback or cross-check whenever `nl-supermarkt` misses an item, is not synced, or needs a live anonymous Albert Heijn lookup. Note that its MCP server (`supermarket-mcp`) targets UK providers in its tool schema, while its bundled CLI (`supermarket search "<query>" --provider ah --json` or `supermarket search --batch - --provider ah`) queries Albert Heijn NL anonymously with no account required.
  - **`besparro` (final basket & cart links)**: Reserve Besparro for final batched `price_text_list`, `optimize_basket`, 90-day `get_price_history` cross-checks, and AH/Jumbo `get_cart_links` to avoid hitting Besparro's per-minute rate limit. Whenever `storesApplied` differs from `.env` `PREFERRED_STORES`, pass `stores: [...]` explicitly.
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
