# Benchmark

_Measured 2026-12-24 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5635 | 4061 | 331 | 1243 | 72.1% | 5.9% |
| APIs.guru | 2069 | 1232 | 177 | 660 | 59.5% | 8.6% |
| n0shake/Public-APIs | 480 | 349 | 28 | 103 | 72.7% | 5.8% |
| public-api-lists/public-api-lists | 837 | 684 | 28 | 125 | 81.7% | 3.3% |
| public-apis/public-apis | 2879 | 2316 | 113 | 450 | 80.4% | 3.9% |
