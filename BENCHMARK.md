# Benchmark

_Measured 2026-12-18 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5555 | 4030 | 334 | 1191 | 72.5% | 6% |
| APIs.guru | 2069 | 1235 | 177 | 657 | 59.7% | 8.6% |
| n0shake/Public-APIs | 480 | 351 | 28 | 101 | 73.1% | 5.8% |
| public-api-lists/public-api-lists | 837 | 692 | 28 | 117 | 82.7% | 3.3% |
| public-apis/public-apis | 2799 | 2276 | 116 | 407 | 81.3% | 4.1% |
