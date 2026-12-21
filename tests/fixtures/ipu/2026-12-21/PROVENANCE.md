# IPU Parline elections table, captured 2026-12-21

- **URL:** https://data.ipu.org/elections/ (final URL the same, no redirect)
- **Fetched:** 2026-12-21, about 12:54 UTC, by the pipeline itself in GitHub Actions (a manual,
  non-publishing run of `update-elections.yml`, run 50802848688), through `Fetcher` + `trust_bundle`.
  The file is the rejected page the run kept in its artifact (`rejected/pages/ipu/0.body`).
- **HTTP status:** 200, `text/html; charset=UTF-8`, 411094 bytes, 1 attempt
- **SHA-256 of `elections.html`:** 89d722a70cf6bfef8e107c4106041272aa678a32e5740e895f1fc13890b76aad
  (the same value as in the run's `rejected/pages/index.json`)
- **Why it is kept:** IPU renamed the column "Principal mode of designation of members" to
  "Designation of members" (the 2026-10-18 capture still has the old text). The adapter then found
  no table. Nothing else in the table changed: 279 body rows, the same columns in the same order,
  the same designation values.
- **Used by:** `tests/adapters/test_ipu.py`, `tests/unit/test_ledger.py`
