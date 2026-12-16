# Data shape

*Generated 2026-12-16T00:25:47Z by `wss schema` from the derived rows. Do not hand-edit — regenerate after any derive.*

**You should not need to download anything to read this.**

- **162,843 observations** across 4 partition(s), in **1 series**
  - `snowflake.marketplace.listings` — 162,843 rows, **4748 entities**
- Raw: 13 file(s), 1,240,091 bytes on disk, 13 capture date(s), 2026-09-24 → 2026-12-16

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
| `listed` | snowflake.marketplace.listings | 54,281 | 4748 | bool | count | 1 | `1` |
| `product_slug` | snowflake.marketplace.listings | 54,281 | 4748 | text |  | 4752 | `1q-1q-us-consumer-audien`, `1q-1q-us-consumer-foot-t`, `2150-datavault-builder-a` |
| `slug_first_token` | snowflake.marketplace.listings | 54,281 | 4748 | text |  | 1119 | `1q`, `2150`, `2iq` |

## Partitions

- `derived/observations/2026-09.csv.gz`
- `derived/observations/2026-10.csv.gz`
- `derived/observations/2026-11.csv.gz`
- `derived/observations/2026-12.csv.gz`
