# Benchmark

_Measured 2026-12-06 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5435 | 3928 | 334 | 1173 | 72.3% | 6.1% |
| APIs.guru | 2069 | 1241 | 179 | 649 | 60% | 8.7% |
| n0shake/Public-APIs | 480 | 356 | 28 | 96 | 74.2% | 5.8% |
| public-api-lists/public-api-lists | 837 | 693 | 30 | 114 | 82.8% | 3.6% |
| public-apis/public-apis | 2678 | 2164 | 114 | 400 | 80.8% | 4.3% |
