# Benchmark

_Measured 2026-12-25 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5635 | 4108 | 336 | 1191 | 72.9% | 6% |
| APIs.guru | 2069 | 1243 | 178 | 648 | 60.1% | 8.6% |
| n0shake/Public-APIs | 480 | 349 | 27 | 104 | 72.7% | 5.6% |
| public-api-lists/public-api-lists | 837 | 693 | 28 | 116 | 82.8% | 3.3% |
| public-apis/public-apis | 2879 | 2348 | 117 | 414 | 81.6% | 4.1% |
