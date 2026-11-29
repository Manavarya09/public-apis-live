# Benchmark

_Measured 2026-11-29 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5333 | 3848 | 319 | 1166 | 72.2% | 6% |
| APIs.guru | 2069 | 1242 | 179 | 648 | 60% | 8.7% |
| n0shake/Public-APIs | 480 | 356 | 26 | 98 | 74.2% | 5.4% |
| public-api-lists/public-api-lists | 837 | 687 | 28 | 122 | 82.1% | 3.3% |
| public-apis/public-apis | 2576 | 2084 | 99 | 393 | 80.9% | 3.8% |
