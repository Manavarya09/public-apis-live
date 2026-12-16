# Benchmark

_Measured 2026-12-16 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5525 | 3999 | 330 | 1196 | 72.4% | 6% |
| APIs.guru | 2069 | 1230 | 178 | 661 | 59.4% | 8.6% |
| n0shake/Public-APIs | 480 | 350 | 26 | 104 | 72.9% | 5.4% |
| public-api-lists/public-api-lists | 837 | 694 | 27 | 116 | 82.9% | 3.2% |
| public-apis/public-apis | 2769 | 2250 | 112 | 407 | 81.3% | 4% |
