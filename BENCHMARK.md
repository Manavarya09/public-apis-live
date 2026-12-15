# Benchmark

_Measured 2026-12-15 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5525 | 4006 | 327 | 1192 | 72.5% | 5.9% |
| APIs.guru | 2069 | 1246 | 176 | 647 | 60.2% | 8.5% |
| n0shake/Public-APIs | 480 | 348 | 25 | 107 | 72.5% | 5.2% |
| public-api-lists/public-api-lists | 837 | 694 | 28 | 115 | 82.9% | 3.3% |
| public-apis/public-apis | 2769 | 2244 | 112 | 413 | 81% | 4% |
