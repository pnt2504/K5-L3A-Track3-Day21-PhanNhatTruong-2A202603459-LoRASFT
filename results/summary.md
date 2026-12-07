# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.20 | 0.15 | 1.00 | 947 | 9032 | live |
| base-tool-few | tool | few | 0.37 | 0.35 | 1.00 | 1921 | 10898 | live |
| base-sql-few | sql | few | 0.30 | 0.15 | 0.62 | 471 | 1679 | live |
| adapted-tool-zero | tool | zero | 0.95 | 0.90 | 1.00 | 1034 | 3201 | live |
| adapted-sql-few | sql | few | 0.42 | 0.35 | 0.97 | 471 | 1229 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.35,
  "adapted": 0.9
 },
 "tokens_per_solved": {
  "base_best": 10898,
  "adapted": 3201
 },
 "regression": {
  "contract": "sql",
  "base": 0.15,
  "adapted": 0.35,
  "delta": 0.2
 }
}
```
