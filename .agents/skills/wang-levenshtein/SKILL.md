---
name: wang-levenshtein
description: "Compute edit distance, similarity permille and Hamming mismatch counts."
---

<!-- wang-library-agent-skill:v1 -->
# wang-levenshtein

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-levenshtein`, manifest version `0.1.0`, entry `src/Lib.wang`.
- Historical reviewed source revision: `571dd97736ce3c69d76d4bbd2323c1e4b3fefd57` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Levenshtein = { git = "https://github.com/neko233-com/wang-levenshtein", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Levenshtein;`. Do not silently update an existing lock.

## Choose the API

`Distance`, `RatioPermille`, `Hamming`

- Use Hamming only for equal lengths (negative means mismatch), and bounded strings for edit distance.

## Boundaries

- Similarity is not identity/authentication; avoid uncontrolled quadratic text comparisons.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Levenshtein.test.wang`.
- Example from repo root: `wang test tests/Levenshtein.test.wang --strict -j 1` and `wang test tests/Levenshtein.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

DistanceWithBudget(a,b,maxCells) checks the DP cell product before allocation and returns -1 when exhausted. Distance uses a default 16,777,216 cell budget; RatioPermille propagates -1. Equal/empty strings use constant-time result after length checks. The DP keeps one row over the shorter Unicode scalar sequence, with linear decoded character storage, not a full matrix. Hamming compares scalar positions, -1 on unequal lengths.

Canonical migration acceptance: Mac arm64 source VM compiler SHA-256 1975465df82c77aa5a1f0f45088ec0c3f355f11a955b85b089da4dc1e821930b, strict ownership zero and 2/2 targeted tests; no native/cross-platform rerun. Preserve exact resolver locks.
