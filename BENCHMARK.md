# Benchmark

_Measured 2026-12-23 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5635 | 4111 | 330 | 1194 | 73% | 5.9% |
| APIs.guru | 2069 | 1243 | 176 | 650 | 60.1% | 8.5% |
| n0shake/Public-APIs | 480 | 349 | 27 | 104 | 72.7% | 5.6% |
| public-api-lists/public-api-lists | 837 | 691 | 27 | 119 | 82.6% | 3.2% |
| public-apis/public-apis | 2879 | 2351 | 113 | 415 | 81.7% | 3.9% |
