# Benchmark

_Measured 2026-12-21 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5635 | 4056 | 337 | 1242 | 72% | 6% |
| APIs.guru | 2069 | 1221 | 179 | 669 | 59% | 8.7% |
| n0shake/Public-APIs | 480 | 350 | 28 | 102 | 72.9% | 5.8% |
| public-api-lists/public-api-lists | 837 | 678 | 28 | 131 | 81% | 3.3% |
| public-apis/public-apis | 2879 | 2324 | 118 | 437 | 80.7% | 4.1% |
