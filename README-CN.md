# wang-levenshtein

[English](README.md) | 简体中文

纯 Wang 编辑距离库：Levenshtein 距离、千分比相似度、Hamming 距离。

## API

- `Distance(a, b) -> int64`
- `RatioPermille(a, b) -> int64`（0..1000，两个空串为 `1000`）
- `Hamming(a, b) -> int64`（长度不同返回 `-1`）

## 依赖示例

```toml
[dependencies]
Levenshtein = { git = "https://github.com/neko233-com/wang-levenshtein", branch = "main" }
```

## 测试

```bash
wang test tests/Levenshtein.test.wang
wang test --native tests/Levenshtein.test.wang
```

DistanceWithBudget(a,b,maxCells) 在分配前检查动态规划单元积，超预算返回 -1；Distance 默认 16,777,216 单元，RatioPermille 传递 -1。相等/空串直接返回；仅保留较短字符序列的一行 DP，字符解码占线性空间，不分配完整矩阵。Hamming 按 Unicode 标量比较，不等长返回 -1。
