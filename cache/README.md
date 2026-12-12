# Local Deal & Price Cache (`cache/`)

This folder is tracked in Git (via this `README.md`), while **all other files placed inside `cache/` are gitignored**. Agents and scripts use it to reuse active deals and avoid redundant MCP/API calls—especially against rate-limited servers like `besparro`.

## Agent & Script Rules

1. **Read & prune first (Stage 0)**:
   - Before querying any MCP server, read `cache/deals.json` (if it exists) and any other cached files in `cache/`.
   - Compare every entry's `valid_until` (`YYYY-MM-DD`) against today's date. **Discard/remove** any entry (and any `folders_fetched` entry) where `valid_until < today`.
   - Reuse all still-valid deals matching `.env` `PREFERRED_STORES` (and note their `valid_until` deadline). If `folders_fetched.<store>.valid_until >= today`, skip re-pulling that store's weekly folder.
2. **Research uncached items on fast/dedicated servers first**:
   - Only query external servers for ingredients/stores not already covered by valid cache entries.
   - Pull broad research and weekly folders from dedicated or unlimited servers (`nl-supermarkt`, `ah-account-*` when enabled, or batched `open-supermarkets` CLI) **before** calling `besparro`.
3. **Write back immediately**:
   - Save newly discovered promos and prices to `cache/deals.json` with a mandatory `valid_until`:
     - **Weekly promos / folder deals**: `valid_until` = promotion end date (`YYYY-MM-DD`).
     - **Regular shelf prices (no promo)**: `valid_until` = short TTL (e.g., 7 days from `fetched_at`).
   - Record `folders_fetched.<store>` whenever a store's weekly folder is pulled so subsequent hauls in the same week skip re-fetching it.
4. **Surface deadlines**: When citing a cached deal in a grocery haul, display its `valid_until` date (e.g., `valid until 2026-12-13`).

## Recommended Schema (`cache/deals.json`)

```json
{
  "updated_at": "2026-12-12",
  "folders_fetched": {
    "albert-heijn": {
      "valid_until": "2026-12-13",
      "fetched_at": "2026-12-12",
      "source": "nl-supermarkt"
    }
  },
  "deals": [
    {
      "product": "AH Halfvolle melk 1L",
      "query": "halfvolle melk",
      "store": "albert-heijn",
      "price": 1.19,
      "unit_price": "1.19 €/l",
      "pack_size": "1 l",
      "promo": "Bonus: 25% korting",
      "valid_from": "2026-12-07",
      "valid_until": "2026-12-13",
      "fetched_at": "2026-12-12",
      "source": "nl-supermarkt"
    }
  ]
}
```
