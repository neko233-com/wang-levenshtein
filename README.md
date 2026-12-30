# wang-levenshtein

English | [简体中文](README-CN.md)

Levenshtein edit distance, similarity permille and Hamming distance in pure Wang.

## API

- `Distance(a, b) -> int64`
- `RatioPermille(a, b) -> int64` (0..1000, `1000` for two empty strings)
- `Hamming(a, b) -> int64` (`-1` when lengths differ)

## Dependency example

```toml
[dependencies]
Levenshtein = { git = "https://github.com/neko233-com/wang-levenshtein", branch = "main" }
```

## Test

```bash
wang test tests/Levenshtein.test.wang
wang test --native tests/Levenshtein.test.wang
```

DistanceWithBudget(a,b,maxCells) checks the DP cell product before allocation and returns -1 when exhausted. Distance uses a default 16,777,216 cell budget; RatioPermille propagates -1. Equal/empty strings use constant-time result after length checks. The DP keeps one row over the shorter Unicode scalar sequence, with linear decoded character storage, not a full matrix. Hamming compares scalar positions, -1 on unequal lengths.
