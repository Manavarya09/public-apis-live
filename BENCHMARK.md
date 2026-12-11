# Benchmark

_Measured 2026-12-11 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5493 | 4013 | 306 | 1174 | 73.1% | 5.6% |
| APIs.guru | 2069 | 1264 | 157 | 648 | 61.1% | 7.6% |
| n0shake/Public-APIs | 480 | 352 | 27 | 101 | 73.3% | 5.6% |
| public-api-lists/public-api-lists | 837 | 693 | 29 | 115 | 82.8% | 3.5% |
| public-apis/public-apis | 2736 | 2230 | 107 | 399 | 81.5% | 3.9% |
