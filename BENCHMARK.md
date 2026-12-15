# Benchmark

_Measured 2026-12-15 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5525 | 3996 | 329 | 1200 | 72.3% | 6% |
| APIs.guru | 2069 | 1244 | 178 | 647 | 60.1% | 8.6% |
| n0shake/Public-APIs | 480 | 351 | 27 | 102 | 73.1% | 5.6% |
| public-api-lists/public-api-lists | 837 | 692 | 29 | 116 | 82.7% | 3.5% |
| public-apis/public-apis | 2769 | 2232 | 110 | 427 | 80.6% | 4% |
