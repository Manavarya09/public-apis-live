# Benchmark

_Measured 2026-12-16 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5525 | 4005 | 331 | 1189 | 72.5% | 6% |
| APIs.guru | 2069 | 1245 | 178 | 646 | 60.2% | 8.6% |
| n0shake/Public-APIs | 480 | 353 | 27 | 100 | 73.5% | 5.6% |
| public-api-lists/public-api-lists | 837 | 695 | 27 | 115 | 83% | 3.2% |
| public-apis/public-apis | 2769 | 2237 | 112 | 420 | 80.8% | 4% |
