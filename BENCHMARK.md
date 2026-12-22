# Benchmark

_Measured 2026-12-22 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5635 | 4117 | 334 | 1184 | 73.1% | 5.9% |
| APIs.guru | 2069 | 1247 | 178 | 644 | 60.3% | 8.6% |
| n0shake/Public-APIs | 480 | 346 | 27 | 107 | 72.1% | 5.6% |
| public-api-lists/public-api-lists | 837 | 694 | 29 | 114 | 82.9% | 3.5% |
| public-apis/public-apis | 2879 | 2355 | 116 | 408 | 81.8% | 4% |
