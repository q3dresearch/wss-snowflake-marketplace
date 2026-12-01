# Data shape

*Generated 2026-12-01T22:41:51Z by `wss schema` from the derived rows. Do not hand-edit — regenerate after any derive.*

**You should not need to download anything to read this.**

- **136,992 observations** across 4 partition(s), in **1 series**
  - `snowflake.marketplace.listings` — 136,992 rows, **4581 entities**
- Raw: 11 file(s), 1,040,479 bytes on disk, 11 capture date(s), 2026-09-24 → 2026-12-01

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
| `listed` | snowflake.marketplace.listings | 45,664 | 4581 | bool | count | 1 | `1` |
| `product_slug` | snowflake.marketplace.listings | 45,664 | 4581 | text |  | 4611 | `1q-1q-us-consumer-audien`, `1q-1q-us-consumer-foot-t`, `2150-datavault-builder-a` |
| `slug_first_token` | snowflake.marketplace.listings | 45,664 | 4581 | text |  | 1096 | `1q`, `2150`, `2iq` |

## Partitions

- `derived/observations/2026-09.csv.gz`
- `derived/observations/2026-10.csv.gz`
- `derived/observations/2026-11.csv.gz`
- `derived/observations/2026-12.csv.gz`
