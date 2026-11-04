part_dt|golden_answer|base_y | target_y|dubai_diff_d1*|dubai_diff_d2|...| dubai_diff_d30|brent_diff_d1|brent_diff_d2|brent_diff_d3|...|brent_diff_d30|wti_diff_d1|wti_diff_d2|....|wti_diff_d30|
---
|2026-01-01|1,681.33|1689.6|+1.73|
|2026-01-02|1692.15||1681.33|+10.82|
|2026-01-03|1686.56|1692.15|-5.59|

part_dt : Exact day of answer
golden_answer : Exact price form Opinet, It would be filled by pipeline in the future
base_y : lag result of previous day
target_y : lag diff from previous_day. This would be actual Y which my model shoud predict.

dubai_diff_d1 , dubai_diff_d2, .... dubai_diff_d30
: actual diff in USD shown price.
Ex)
dubai_diff_d1 of (2026-01-01 ) =  (dubai_price of 2026-01-01) - (dubai price of 2025-12-31)
dubai_diff_d2 of (2026-01-01 ) =  (dubai_price of 2025-12-31) - (dubai price of 2025-12-30)

Same way of calculation in other source of crude oil.

---

## 예시 표 (실데이터, 2026-11-04 조회)

- 국내가: 휘발유(B027) 전국평균, 원/L
- 원유: USD/배럴, 휴장일은 직전 거래일 값으로 채움(LOCF) → 휴장일의 하루 변화 = 0
- 피처 정의 (1차 모델): `t`행의 `X_diff_dn` = `X(t−n) − X(t−n−1)` = **n일 전 그 하루의 변화** (누적 아님). `t`행에는 `t−1`까지의 정보만 들어감

| part_dt | golden_answer | base_y | target_y | dubai_d1 | dubai_d2 | dubai_d3 | … | dubai_d30 | brent_d1 | brent_d2 | brent_d3 | … | brent_d30 | wti_d1 | wti_d2 | wti_d3 | … | wti_d30 |
|---|---:|---:|---:|---:|---:|---:|:-:|---:|---:|---:|---:|:-:|---:|---:|---:|---:|:-:|---:|
| 2026-01-01 | 1727.62 | 1728.82 | −1.20 | −0.15 | +0.48 | −0.94 | … | −0.51 | −1.07 | −0.02 | +1.30 | … | −0.72 | −0.53 | −0.13 | +1.34 | … | −0.68 |
| 2026-01-02 | 1726.61 | 1727.62 | −1.01 | 0.00 | −0.15 | +0.48 | … | −0.36 | 0.00 | −1.07 | −0.02 | … | +0.22 | 0.00 | −0.53 | −0.13 | … | +0.31 |
| 2026-01-03 | 1725.26 | 1726.61 | −1.35 | −1.27 | 0.00 | −0.15 | … | +0.12 | −0.10 | 0.00 | −1.07 | … | +0.59 | −0.10 | 0.00 | −0.53 | … | +0.72 |

검산 예시 (2026-01-01 행)
- `target_y` = 1727.62 − 1728.82 = −1.20
- `dubai_d1` = Dubai(12-31) − Dubai(12-30) = 61.59 − 61.74 = −0.15
- `dubai_d30` = Dubai(12-02) − Dubai(12-01) = 63.75 − 64.26 = −0.51
- 2026-01-02 행의 `d1` = 0.00 → 01-01은 원유 휴장일(LOCF)

If null, then LOCF interpolation.
