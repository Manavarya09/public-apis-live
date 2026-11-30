# Benchmark

_Measured 2026-11-30 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5376 | 3840 | 317 | 1219 | 71.4% | 5.9% |
| APIs.guru | 2069 | 1241 | 176 | 652 | 60% | 8.5% |
| n0shake/Public-APIs | 480 | 347 | 26 | 107 | 72.3% | 5.4% |
| public-api-lists/public-api-lists | 837 | 678 | 31 | 128 | 81% | 3.7% |
| public-apis/public-apis | 2619 | 2084 | 100 | 435 | 79.6% | 3.8% |
