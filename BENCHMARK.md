# Benchmark

_Measured 2026-12-04 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5406 | 3915 | 323 | 1168 | 72.4% | 6% |
| APIs.guru | 2069 | 1233 | 177 | 659 | 59.6% | 8.6% |
| n0shake/Public-APIs | 480 | 358 | 26 | 96 | 74.6% | 5.4% |
| public-api-lists/public-api-lists | 837 | 691 | 29 | 117 | 82.6% | 3.5% |
| public-apis/public-apis | 2649 | 2160 | 106 | 383 | 81.5% | 4% |
