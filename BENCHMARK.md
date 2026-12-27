# Benchmark

_Measured 2026-12-27 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5708 | 4140 | 340 | 1228 | 72.5% | 6% |
| APIs.guru | 2069 | 1227 | 179 | 663 | 59.3% | 8.7% |
| n0shake/Public-APIs | 480 | 353 | 27 | 100 | 73.5% | 5.6% |
| public-api-lists/public-api-lists | 837 | 683 | 29 | 125 | 81.6% | 3.5% |
| public-apis/public-apis | 2952 | 2400 | 119 | 433 | 81.3% | 4% |
