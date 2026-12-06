# Benchmark

_Measured 2026-12-06 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5435 | 3931 | 328 | 1176 | 72.3% | 6% |
| APIs.guru | 2069 | 1244 | 177 | 648 | 60.1% | 8.6% |
| n0shake/Public-APIs | 480 | 355 | 26 | 99 | 74% | 5.4% |
| public-api-lists/public-api-lists | 837 | 692 | 30 | 115 | 82.7% | 3.6% |
| public-apis/public-apis | 2678 | 2166 | 110 | 402 | 80.9% | 4.1% |
