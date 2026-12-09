# Grocery Haul & Recipe Project Rules

This document defines the directory layout, formatting rules, and templates for this project so users and agents can immediately follow a consistent structure.

## Directory Structure

```text
.
├── AGENTS.md       # Agent setup & verification runbook (see GEMINI.md)
├── GEMINI.md       # Imports @AGENTS.md for Gemini CLI discovery
├── rules.md        # Project structure, formatting rules, and templates
├── favorites.md    # Index page linking to favorite recipes in recipes/
├── recipes/        # Individual recipe Markdown files (kebab-case.md)
└── .env.template   # Template for SUPERMARKET_LOCATION, PREFERRED_STORES, & token paths
```

## Core Rules

- **Strict Metric Units**: Every measurement in recipes must use metric units (`g`, `kg`, `ml`, `l`, `cm`, `°C`, `min`, `h`). Do not use imperial units (`oz`, `lb`, `°F`) or informal volume spoons/cups (`tbsp`, `tsp`, `cup`); convert liquids and spices to `ml` or `g` (e.g., `15 ml` instead of `1 tbsp`, `5 ml` instead of `1 tsp`). For whole produce or eggs, include weight in `g` alongside count where helpful (e.g., `150 g yellow onion (1 medium)`).
- **Bullet-Point Format**: Both `[ingredients total]` (`## Ingredients Total`) and `[cooking method]` (`## Cooking Method`) must be formatted strictly as Markdown bullet lists (`- `). Do not use numbered lists in the cooking method.
- **File Naming**: Save each recipe as a lowercase kebab-case Markdown file inside `recipes/` (for example, `recipes/hong-shao-rou.md`).
- **Favorites Index (`favorites.md`)**: `favorites.md` is strictly an indexing page. Only list links to the corresponding `.md` files in `recipes/`—do not duplicate ingredient lists or instructions there.
- **Authenticity & Achievability**: Recipes should be as authentic as possible in ingredients and technique, while remaining achievable using groceries bought from Dutch supermarkets. Where a niche authentic ingredient isn't stocked at a standard Dutch supermarket, note a practical supermarket fallback alongside the authentic item.
- **Grocery Pricing & Pantry Sourcing**: Read `SUPERMARKET_LOCATION`, `PREFERRED_STORES`, `INCLUDE_JOYBUY`, and `PANTRY_BASICS` from `.env` when configured (falling back to **Almere Poort**, `albert-heijn,plus`, and Joybuy enabled if `.env` is not set), and optimize by pack size and unit price (`€/kg`, `€/l`, `€/stuk`). When `INCLUDE_JOYBUY` is enabled, **Joybuy** may also be included for shelf-stable and specialty **pantry items** (e.g., sauces, spices, rice wines, rock sugar, oils, dry goods). Skip or confirm items listed in `PANTRY_BASICS` so the user doesn't buy duplicates already in stock.
- **MCP Load-Balancing & Store Accounts**:
  - **Albert Heijn (`ah-account-*`)**: Query whichever `albert-heijn-mcp` servers are configured (`ah-account-1`, and `ah-account-2` if present) as the primary source for all **Albert Heijn** lookups—product searches (`ah_search_products`), weekly Bonus folders (`ah_get_bonus_offers`), and **Mijn Bonus Box** personal offers (`ah_get_personal_offers` on each configured account)—offloading AH queries from Besparro. Ask before calling `ah_activate_personal_offer` since AH limits weekly activations and they cannot be undone. If no `ah-account-*` server is configured (and `albert-heijn` is in `PREFERRED_STORES`), fall back to `besparro`.
  - **Besparro (`besparro`)**: Reserve Besparro for non-AH stores in `PREFERRED_STORES` (passing `stores: [...]` explicitly whenever `storesApplied` differs from `.env` `PREFERRED_STORES`), 90-day price history (`get_price_history`), cross-store basket optimization (`price_text_list` / `optimize_basket`), and cart-link generation (`get_cart_links`)—preferring single batched `price_text_list` calls over many individual searches to stay well within Besparro's per-minute rate limit.
  - **Optional Jumbo (`jumbo`)**: If configured, use `jumbo` only for personal Jumbo Extra's loyalty points, digital receipts (*kassabonnen*), and Jumbo lists; keep public Jumbo pricing and promos in Besparro.
  - **Checkout Split Note**: When a winning deal comes from a personal Bonus Box (especially when multiple AH accounts are configured), explicitly tag whether it belongs to **`ah-account-1`** or **`ah-account-2`** so the right Bonus card is scanned at checkout.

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
