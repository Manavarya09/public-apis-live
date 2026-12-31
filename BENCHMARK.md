# Benchmark

_Measured 2026-12-31 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5708 | 4100 | 338 | 1270 | 71.8% | 5.9% |
| APIs.guru | 2069 | 1236 | 182 | 651 | 59.7% | 8.8% |
| n0shake/Public-APIs | 480 | 350 | 28 | 102 | 72.9% | 5.8% |
| public-api-lists/public-api-lists | 837 | 660 | 24 | 153 | 78.9% | 2.9% |
| public-apis/public-apis | 2952 | 2355 | 118 | 479 | 79.8% | 4% |
