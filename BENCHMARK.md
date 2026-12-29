# Benchmark

_Measured 2026-12-29 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5708 | 4162 | 341 | 1205 | 72.9% | 6% |
| APIs.guru | 2069 | 1229 | 179 | 661 | 59.4% | 8.7% |
| n0shake/Public-APIs | 480 | 354 | 29 | 97 | 73.8% | 6% |
| public-api-lists/public-api-lists | 837 | 686 | 28 | 123 | 82% | 3.3% |
| public-apis/public-apis | 2952 | 2418 | 120 | 414 | 81.9% | 4.1% |
