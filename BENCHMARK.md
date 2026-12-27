# Benchmark

_Measured 2026-12-27 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5708 | 4173 | 335 | 1200 | 73.1% | 5.9% |
| APIs.guru | 2069 | 1243 | 178 | 648 | 60.1% | 8.6% |
| n0shake/Public-APIs | 480 | 353 | 28 | 99 | 73.5% | 5.8% |
| public-api-lists/public-api-lists | 837 | 693 | 27 | 117 | 82.8% | 3.2% |
| public-apis/public-apis | 2952 | 2409 | 116 | 427 | 81.6% | 3.9% |
