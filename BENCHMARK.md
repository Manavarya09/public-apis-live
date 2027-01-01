# Benchmark

_Measured 2027-01-01 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5736 | 4117 | 337 | 1282 | 71.8% | 5.9% |
| APIs.guru | 2069 | 1241 | 180 | 648 | 60% | 8.7% |
| n0shake/Public-APIs | 480 | 348 | 28 | 104 | 72.5% | 5.8% |
| public-api-lists/public-api-lists | 837 | 658 | 26 | 153 | 78.6% | 3.1% |
| public-apis/public-apis | 2980 | 2363 | 116 | 501 | 79.3% | 3.9% |
