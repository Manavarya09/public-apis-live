# Benchmark

_Measured 2026-12-13 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5493 | 3989 | 322 | 1182 | 72.6% | 5.9% |
| APIs.guru | 2069 | 1244 | 177 | 648 | 60.1% | 8.6% |
| n0shake/Public-APIs | 480 | 352 | 26 | 102 | 73.3% | 5.4% |
| public-api-lists/public-api-lists | 837 | 695 | 27 | 115 | 83% | 3.2% |
| public-apis/public-apis | 2736 | 2224 | 105 | 407 | 81.3% | 3.8% |
