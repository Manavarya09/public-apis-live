# Benchmark

_Measured 2026-12-09 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5435 | 3939 | 307 | 1189 | 72.5% | 5.6% |
| APIs.guru | 2069 | 1258 | 157 | 654 | 60.8% | 7.6% |
| n0shake/Public-APIs | 480 | 353 | 27 | 100 | 73.5% | 5.6% |
| public-api-lists/public-api-lists | 837 | 692 | 28 | 117 | 82.7% | 3.3% |
| public-apis/public-apis | 2678 | 2160 | 108 | 410 | 80.7% | 4% |
