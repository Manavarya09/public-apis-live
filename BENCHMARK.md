# Benchmark

_Measured 2026-12-12 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5493 | 4017 | 303 | 1173 | 73.1% | 5.5% |
| APIs.guru | 2069 | 1265 | 157 | 647 | 61.1% | 7.6% |
| n0shake/Public-APIs | 480 | 353 | 26 | 101 | 73.5% | 5.4% |
| public-api-lists/public-api-lists | 837 | 697 | 26 | 114 | 83.3% | 3.1% |
| public-apis/public-apis | 2736 | 2230 | 106 | 400 | 81.5% | 3.9% |
