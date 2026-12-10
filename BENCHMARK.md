# Benchmark

_Measured 2026-12-10 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5435 | 3942 | 317 | 1176 | 72.5% | 5.8% |
| APIs.guru | 2069 | 1241 | 176 | 652 | 60% | 8.5% |
| n0shake/Public-APIs | 480 | 349 | 25 | 106 | 72.7% | 5.2% |
| public-api-lists/public-api-lists | 837 | 697 | 27 | 113 | 83.3% | 3.2% |
| public-apis/public-apis | 2678 | 2186 | 101 | 391 | 81.6% | 3.8% |
