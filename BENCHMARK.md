# Benchmark

_Measured 2027-01-01 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5708 | 4141 | 347 | 1220 | 72.5% | 6.1% |
| APIs.guru | 2069 | 1234 | 182 | 653 | 59.6% | 8.8% |
| n0shake/Public-APIs | 480 | 349 | 28 | 103 | 72.7% | 5.8% |
| public-api-lists/public-api-lists | 837 | 688 | 30 | 119 | 82.2% | 3.6% |
| public-apis/public-apis | 2952 | 2392 | 122 | 438 | 81% | 4.1% |
