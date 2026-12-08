# Data shape

*Generated 2026-12-08T15:33:42Z by `wss schema` from the derived rows. Do not hand-edit — regenerate after any derive.*

**You should not need to download anything to read this.**

- **149,841 observations** across 4 partition(s), in **1 series**
  - `snowflake.marketplace.listings` — 149,841 rows, **4673 entities**
- Raw: 12 file(s), 1,139,582 bytes on disk, 12 capture date(s), 2026-09-24 → 2026-12-08

## Sources

| source | cadence | endpoints | storage | personal data | licence |
| --- | --- | ---: | --- | --- | --- |
| `snowflake.marketplace.listings` | weekly | 1 | git | none | NOT ESTABLISHED (checked 2026-09-24). app.snowflake.com/robo |

## Columns

```
series_id, entity_id, observed_at, captured_at, metric, value, unit, source_id, raw_ref, parser_version
```

`entity_id` looks like: **snowflake.marketplace.listings** `GZ1M6Z10S5AI`, `GZ1M6Z10S5EE`, `GZ1M6Z1365UP`

## Metrics

| metric | series | rows | entities | type | unit | distinct | range / samples |
| --- | --- | ---: | ---: | --- | --- | ---: | --- |
| `listed` | snowflake.marketplace.listings | 49,947 | 4673 | bool | count | 1 | `1` |
| `product_slug` | snowflake.marketplace.listings | 49,947 | 4673 | text |  | 4665 | `1q-1q-us-consumer-audien`, `1q-1q-us-consumer-foot-t`, `2150-datavault-builder-a` |
| `slug_first_token` | snowflake.marketplace.listings | 49,947 | 4673 | text |  | 1108 | `1q`, `2150`, `2iq` |

## Partitions

- `derived/observations/2026-09.csv.gz`
- `derived/observations/2026-10.csv.gz`
- `derived/observations/2026-11.csv.gz`
- `derived/observations/2026-12.csv.gz`
