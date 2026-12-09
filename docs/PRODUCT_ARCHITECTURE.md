# SaleCheck product architecture

## Product decisions

- **Audience:** individual consumers and shoppers.
- **Access:** public, no account required for the core experience.
- **Default privacy posture:** do not require a name, email address, account, or product watchlist to check a deal.
- **Current deployment:** static GitHub Pages site. There is no server-side price collection or live retailer integration today.

## Current prototype boundary

The current page accepts a product label, a current price, and an advertised reference price. Its historical series is a fixed illustrative 90-day sample. It is not matched to the entered product and must never be presented as verified retailer history. The UI now calls this out next to the inputs and chart.

## Recommended public MVP architecture

1. **Accessible client experience**
   - Static, responsive web app.
   - No sign-in wall for one-off checks.
   - Clear keyboard focus, labels, validation, and screen-reader status announcements.
2. **Analysis layer**
   - Pure functions for discount arithmetic, median, minimum, price-frequency, and verdict evidence.
   - Separate calculations from rendering so they can be tested independently.
   - Never infer a historical deal from missing or sparse observations.
3. **Price-history data contract**
   - Product identity: retailer, canonical product URL, SKU/GTIN where available, variant, currency.
   - Observation: timestamp, observed price, availability, source, and whether the price is promotional.
   - Coverage metadata: first/last observation, observation count, gaps, collection method, and confidence.
4. **Source adapters (future work)**
   - Add retailer or licensed data-provider adapters behind a common interface.
   - Respect provider terms, robots policies, rate limits, and applicable law.
   - Do not claim live coverage until an adapter is implemented, tested, and disclosed.
5. **Transparency**
   - Show source attribution, last checked time, history window, and data gaps.
   - Distinguish observed, estimated, and unavailable data.
   - Describe verdicts as analytical guidance, not legal findings or guarantees.

## Suggested future data shape

```json
{
  "product": {
    "retailer": "Example Store",
    "productUrl": "https://example.com/item",
    "sku": "SKU-123",
    "variant": "Black / 6 qt",
    "currency": "USD"
  },
  "observations": [
    {
      "observedAt": "2026-12-01T12:00:00Z",
      "price": 89.99,
      "availability": "in_stock",
      "source": "provider-id",
      "priceType": "observed"
    }
  ],
  "coverage": {
    "windowDays": 90,
    "observationCount": 1,
    "gapsKnown": true,
    "lastCheckedAt": "2026-12-01T12:00:00Z"
  }
}
```

## Development phases

- **Phase 1 — trust foundation:** make demo-data boundaries unmistakable; document product, privacy, and data requirements.
- **Phase 2 — analysis quality:** extract calculation logic, add tests for edge cases, and avoid strong verdicts when evidence is weak.
- **Phase 3 — real data pilot:** select one lawful, reliable price-data source and one retailer/product category; display attribution and freshness.
- **Phase 4 — public beta:** accessibility, mobile QA, performance, privacy review, error states, and feedback channel.

## Explicit non-goals for the public MVP

- No mandatory accounts.
- No personalized tracking or behavioral advertising requirement.
- No claim that the app can inspect arbitrary product links until URL resolution and retailer data access exist.
- No unsupported accusation that a retailer acted unlawfully.
