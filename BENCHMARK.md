# Benchmark

_Measured 2026-12-02 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5376 | 3887 | 322 | 1167 | 72.3% | 6% |
| APIs.guru | 2069 | 1234 | 179 | 656 | 59.6% | 8.7% |
| n0shake/Public-APIs | 480 | 358 | 26 | 96 | 74.6% | 5.4% |
| public-api-lists/public-api-lists | 837 | 689 | 31 | 117 | 82.3% | 3.7% |
| public-apis/public-apis | 2619 | 2132 | 102 | 385 | 81.4% | 3.9% |
