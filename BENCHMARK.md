# Benchmark

_Measured 2026-12-21 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5619 | 4035 | 332 | 1252 | 71.8% | 5.9% |
| APIs.guru | 2069 | 1217 | 179 | 673 | 58.8% | 8.7% |
| n0shake/Public-APIs | 480 | 344 | 27 | 109 | 71.7% | 5.6% |
| public-api-lists/public-api-lists | 837 | 678 | 27 | 132 | 81% | 3.2% |
| public-apis/public-apis | 2863 | 2313 | 112 | 438 | 80.8% | 3.9% |
