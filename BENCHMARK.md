# Benchmark

_Measured 2026-12-16 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5525 | 4003 | 329 | 1193 | 72.5% | 6% |
| APIs.guru | 2069 | 1238 | 178 | 653 | 59.8% | 8.6% |
| n0shake/Public-APIs | 480 | 352 | 26 | 102 | 73.3% | 5.4% |
| public-api-lists/public-api-lists | 837 | 692 | 27 | 118 | 82.7% | 3.2% |
| public-apis/public-apis | 2769 | 2245 | 111 | 413 | 81.1% | 4% |
