# Benchmark

_Measured 2027-01-02 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5766 | 4226 | 341 | 1199 | 73.3% | 5.9% |
| APIs.guru | 2069 | 1242 | 181 | 646 | 60% | 8.7% |
| n0shake/Public-APIs | 480 | 352 | 28 | 100 | 73.3% | 5.8% |
| public-api-lists/public-api-lists | 837 | 691 | 28 | 118 | 82.6% | 3.3% |
| public-apis/public-apis | 3010 | 2464 | 119 | 427 | 81.9% | 4% |
