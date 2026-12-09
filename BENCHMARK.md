# Benchmark

_Measured 2026-12-09 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5435 | 3933 | 323 | 1179 | 72.4% | 5.9% |
| APIs.guru | 2069 | 1244 | 178 | 647 | 60.1% | 8.6% |
| n0shake/Public-APIs | 480 | 354 | 27 | 99 | 73.8% | 5.6% |
| public-api-lists/public-api-lists | 837 | 695 | 28 | 114 | 83% | 3.3% |
| public-apis/public-apis | 2678 | 2168 | 103 | 407 | 81% | 3.8% |
