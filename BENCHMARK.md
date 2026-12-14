# Benchmark

_Measured 2026-12-14 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5525 | 4028 | 326 | 1171 | 72.9% | 5.9% |
| APIs.guru | 2069 | 1247 | 177 | 645 | 60.3% | 8.6% |
| n0shake/Public-APIs | 480 | 354 | 28 | 98 | 73.8% | 5.8% |
| public-api-lists/public-api-lists | 837 | 692 | 28 | 117 | 82.7% | 3.3% |
| public-apis/public-apis | 2769 | 2259 | 108 | 402 | 81.6% | 3.9% |
