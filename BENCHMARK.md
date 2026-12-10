# Benchmark

_Measured 2026-12-10 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5465 | 3949 | 322 | 1194 | 72.3% | 5.9% |
| APIs.guru | 2069 | 1244 | 176 | 649 | 60.1% | 8.5% |
| n0shake/Public-APIs | 480 | 348 | 24 | 108 | 72.5% | 5% |
| public-api-lists/public-api-lists | 837 | 693 | 29 | 115 | 82.8% | 3.5% |
| public-apis/public-apis | 2708 | 2188 | 107 | 413 | 80.8% | 4% |
