# Benchmark

_Measured 2026-12-30 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5708 | 4150 | 346 | 1212 | 72.7% | 6.1% |
| APIs.guru | 2069 | 1233 | 181 | 655 | 59.6% | 8.7% |
| n0shake/Public-APIs | 480 | 352 | 28 | 100 | 73.3% | 5.8% |
| public-api-lists/public-api-lists | 837 | 689 | 29 | 119 | 82.3% | 3.5% |
| public-apis/public-apis | 2952 | 2400 | 122 | 430 | 81.3% | 4.1% |
