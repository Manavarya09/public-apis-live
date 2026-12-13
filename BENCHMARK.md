# Benchmark

_Measured 2026-12-13 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5525 | 4000 | 323 | 1202 | 72.4% | 5.8% |
| APIs.guru | 2069 | 1246 | 177 | 646 | 60.2% | 8.6% |
| n0shake/Public-APIs | 480 | 352 | 26 | 102 | 73.3% | 5.4% |
| public-api-lists/public-api-lists | 837 | 688 | 27 | 122 | 82.2% | 3.2% |
| public-apis/public-apis | 2769 | 2238 | 106 | 425 | 80.8% | 3.8% |
