# Benchmark

_Measured 2026-12-07 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5435 | 3929 | 325 | 1181 | 72.3% | 6% |
| APIs.guru | 2069 | 1244 | 176 | 649 | 60.1% | 8.5% |
| n0shake/Public-APIs | 480 | 353 | 28 | 99 | 73.5% | 5.8% |
| public-api-lists/public-api-lists | 837 | 691 | 30 | 116 | 82.6% | 3.6% |
| public-apis/public-apis | 2678 | 2166 | 105 | 407 | 80.9% | 3.9% |
