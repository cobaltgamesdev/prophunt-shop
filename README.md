# Remote shop catalogue (D-036, playtest)

The game downloads `catalog.json` at startup / when the shop opens and applies it on top of the built-in catalogue. Prices, sales, dates and the featured list change without a new build. Coins and owned items stay in each player's local save.

## One-time setup
1. Create a **public** GitHub repo (or gist) and upload `catalog.json`.
2. Open the file on GitHub, click **Raw**, copy the URL (it starts with `https://raw.githubusercontent.com/...`).
3. Paste it into `Config/DefaultGame.ini`: `[/Script/PropHunt.PHRemoteShopCatalogProvider]` -> `CatalogUrl="<url>"` (keep the quotes: without them Unreal reads `//` as a comment and drops the rest). Needs one new build, once. Live: `https://raw.githubusercontent.com/cobaltgamesdev/prophunt-shop/main/catalog.json`. Empty = built-in catalogue only. Only `https://` URLs are used.

After that, edit `catalog.json` on GitHub. Raw files can take about 5 minutes to update. The game re-checks at most once a minute.

## Format
```json
{
  "version": 1,
  "featured": ["HAT_CHICKEN_001"],
  "items": {
    "HAT_BUCKET_001": { "price": 150, "forSale": true, "from": "2026-12-01T00:00:00Z", "until": "" }
  }
}
```
- `version`: must be `1`.
- `featured`: cosmetic ids in display order; replaces the in-game featured list (an empty list clears it). Ids that are not for sale are skipped.
- `items`: keyed by cosmetic id. Every field is optional; a missing or empty field keeps the cosmetic's own value.
  - `price`: whole coins, 1 to 1,000,000. Without `price` the item's own in-game price is used.
  - `forSale`: `false` takes the item off sale. `true` puts an item on sale that the game did not flag for the shop, at the `price` given here or, without one, at the item's own in-game price. A `price` alone does not put an unflagged item on sale.
  - `from` / `until`: ISO-8601 UTC (`2026-12-01T00:00:00Z`); `until` is exclusive. An empty string means "keep the in-game date", so a date cannot be removed from here.
- Unknown ids, unknown fields and invalid entries (bad price, bad date) are ignored; the rest of the file still applies. A malformed file is ignored completely.
- At most 2,000 items, file under 512 KB.

Placeholder/disabled items and Default (always owned) items can never be put on sale from this file.

## Limits
- New cosmetic models still need a game update; this file only changes how existing ones are sold.
- The file is public: never put secrets in it.
- If the download fails the game uses the last good copy it saved (`Saved/ShopCatalogCache.json`), then the built-in catalogue. The log line `[Shop] catalogue: remote / cache / built-in` says which one was used.
