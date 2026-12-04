# Benchmark

_Measured 2026-12-04 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5406 | 3891 | 325 | 1190 | 72% | 6% |
| APIs.guru | 2069 | 1236 | 179 | 654 | 59.7% | 8.7% |
| n0shake/Public-APIs | 480 | 354 | 26 | 100 | 73.8% | 5.4% |
| public-api-lists/public-api-lists | 837 | 690 | 30 | 117 | 82.4% | 3.6% |
| public-apis/public-apis | 2649 | 2137 | 105 | 407 | 80.7% | 4% |
