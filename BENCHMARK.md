# Benchmark

_Measured 2026-11-28 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5304 | 3832 | 319 | 1153 | 72.2% | 6% |
| APIs.guru | 2069 | 1242 | 177 | 650 | 60% | 8.6% |
| n0shake/Public-APIs | 480 | 358 | 25 | 97 | 74.6% | 5.2% |
| public-api-lists/public-api-lists | 837 | 691 | 27 | 119 | 82.6% | 3.2% |
| public-apis/public-apis | 2547 | 2067 | 102 | 378 | 81.2% | 4% |
