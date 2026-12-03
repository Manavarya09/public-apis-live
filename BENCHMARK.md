# Benchmark

_Measured 2026-12-03 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5406 | 3900 | 323 | 1183 | 72.1% | 6% |
| APIs.guru | 2069 | 1245 | 177 | 647 | 60.2% | 8.6% |
| n0shake/Public-APIs | 480 | 357 | 26 | 97 | 74.4% | 5.4% |
| public-api-lists/public-api-lists | 837 | 688 | 30 | 119 | 82.2% | 3.6% |
| public-apis/public-apis | 2649 | 2134 | 105 | 410 | 80.6% | 4% |
