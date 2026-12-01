# Benchmark

_Measured 2026-12-01 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5376 | 3892 | 319 | 1165 | 72.4% | 5.9% |
| APIs.guru | 2069 | 1243 | 177 | 649 | 60.1% | 8.6% |
| n0shake/Public-APIs | 480 | 356 | 25 | 99 | 74.2% | 5.2% |
| public-api-lists/public-api-lists | 837 | 687 | 30 | 120 | 82.1% | 3.6% |
| public-apis/public-apis | 2619 | 2130 | 101 | 388 | 81.3% | 3.9% |
