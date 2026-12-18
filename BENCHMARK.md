# Benchmark

_Measured 2026-12-18 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5555 | 4037 | 330 | 1188 | 72.7% | 5.9% |
| APIs.guru | 2069 | 1242 | 178 | 649 | 60% | 8.6% |
| n0shake/Public-APIs | 480 | 351 | 27 | 102 | 73.1% | 5.6% |
| public-api-lists/public-api-lists | 837 | 693 | 29 | 115 | 82.8% | 3.5% |
| public-apis/public-apis | 2799 | 2275 | 110 | 414 | 81.3% | 3.9% |
