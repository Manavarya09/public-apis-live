# Benchmark

_Measured 2026-12-26 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5664 | 4129 | 335 | 1200 | 72.9% | 5.9% |
| APIs.guru | 2069 | 1241 | 177 | 651 | 60% | 8.6% |
| n0shake/Public-APIs | 480 | 354 | 27 | 99 | 73.8% | 5.6% |
| public-api-lists/public-api-lists | 837 | 689 | 29 | 119 | 82.3% | 3.5% |
| public-apis/public-apis | 2908 | 2369 | 116 | 423 | 81.5% | 4% |
