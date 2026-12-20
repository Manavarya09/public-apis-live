# Benchmark

_Measured 2026-12-20 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5587 | 4044 | 335 | 1208 | 72.4% | 6% |
| APIs.guru | 2069 | 1244 | 178 | 647 | 60.1% | 8.6% |
| n0shake/Public-APIs | 480 | 351 | 28 | 101 | 73.1% | 5.8% |
| public-api-lists/public-api-lists | 837 | 689 | 28 | 120 | 82.3% | 3.3% |
| public-apis/public-apis | 2831 | 2283 | 115 | 433 | 80.6% | 4.1% |
