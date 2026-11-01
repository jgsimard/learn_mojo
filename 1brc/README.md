# One Billion Row Challenge
Goal: be faster than Polars.

## Summary

Timings for **10,000,000 rows**, measured November 1, 2026 on an AMD Ryzen 7
9700X (8 physical cores), using Mojo `1.3.0.dev2026110105` and Polars
`2.1.0`.


| Version | What changed? | Time (ms) | Vs Polars | Vs previous | Vs v0 |
| ------- | ------------- | --------: | --------: | ----------: | ----: |
| Polars | | 71.84 | 1.00× | - | 10.80× |
| v0 | Float64 aggregation with owned station strings | 776.01 | 0.09× | - | 1.00× |
| v1 | Borrowed station keys with Float64 | 713.96 | 0.10× | 1.09× | 1.09× |
| v2 | Integer temperature parsing without strings | 634.00 | 0.11× | 1.13× | 1.22× |
| v3 | Pre-hashed station lookup | 576.86 | 0.12× | 1.10× | 1.35× |
| v4 | SIMD temperature parsing | 182.78 | 0.39× | 3.16× | 4.25× |
| v5 | Parallel processing | 98.32 | 0.73× | 1.86× | 7.89× |
| v6 | Memory-mapped input | 17.00 | 4.23× | 5.78× | 45.65× |
| v7 | Unchecked sign-byte load | 16.27 | 4.42× | 1.04× | 47.70× |
| v8 | Fixed-size station table | 14.51 | 4.95× | 1.12× | 53.48× |
| v9 | Sampled station fingerprint | 12.09 | 5.94× | 1.20× | 64.19× |
| v10 | Unchecked fixed-table access | 12.14 | 5.92× | 1.00× | 63.92× |
| v11 | Compact 24-byte aggregation entries | 10.78 | 6.66× | 1.13× | 71.99× |
