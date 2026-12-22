# Benchmark

_Measured 2026-12-22 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5635 | 4080 | 335 | 1220 | 72.4% | 5.9% |
| APIs.guru | 2069 | 1232 | 181 | 656 | 59.5% | 8.7% |
| n0shake/Public-APIs | 480 | 345 | 28 | 107 | 71.9% | 5.8% |
| public-api-lists/public-api-lists | 837 | 686 | 27 | 124 | 82% | 3.2% |
| public-apis/public-apis | 2879 | 2337 | 113 | 429 | 81.2% | 3.9% |
