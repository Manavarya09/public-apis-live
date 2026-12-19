# Benchmark

_Measured 2026-12-19 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5555 | 4009 | 330 | 1216 | 72.2% | 5.9% |
| APIs.guru | 2069 | 1237 | 179 | 653 | 59.8% | 8.7% |
| n0shake/Public-APIs | 480 | 349 | 28 | 103 | 72.7% | 5.8% |
| public-api-lists/public-api-lists | 837 | 689 | 28 | 120 | 82.3% | 3.3% |
| public-apis/public-apis | 2799 | 2255 | 110 | 434 | 80.6% | 3.9% |
