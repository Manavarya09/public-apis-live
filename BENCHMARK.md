# Benchmark

_Measured 2026-11-29 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5373 | 3881 | 325 | 1167 | 72.2% | 6% |
| APIs.guru | 2069 | 1237 | 179 | 653 | 59.8% | 8.7% |
| n0shake/Public-APIs | 480 | 358 | 26 | 96 | 74.6% | 5.4% |
| public-api-lists/public-api-lists | 837 | 685 | 32 | 120 | 81.8% | 3.8% |
| public-apis/public-apis | 2616 | 2121 | 105 | 390 | 81.1% | 4% |
