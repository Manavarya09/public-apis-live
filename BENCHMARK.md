# Benchmark

_Measured 2026-12-28 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5708 | 4169 | 337 | 1202 | 73% | 5.9% |
| APIs.guru | 2069 | 1241 | 179 | 649 | 60% | 8.7% |
| n0shake/Public-APIs | 480 | 352 | 29 | 99 | 73.3% | 6% |
| public-api-lists/public-api-lists | 837 | 690 | 28 | 119 | 82.4% | 3.3% |
| public-apis/public-apis | 2952 | 2410 | 116 | 426 | 81.6% | 3.9% |
