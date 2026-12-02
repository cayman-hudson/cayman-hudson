---
type: spec
capability: marginal-analysis
engagement: perfect-competition
date: 2026-12-02
status: built
built_with: "ChatGPT-assisted workbook generation; see prompt-log entry"
---

# Marginal analysis — model specification

## Purpose

The model determines the profit-maximizing integer allocation of the farm's 64 growing beds among tomatoes, carrots, and mesclun. It reports the resulting seasonal profit, labor use, crop revenues and fertilizer costs, and marginal-cost schedules so the planting decision can be checked against the case's constraints and published acceptance criteria.

## Inputs — the named contract

| Name | Value / derivation | Unit | Source |
|---|---:|---|---|
| `SEASON_WEEKS` | 36 | weeks | Case scenario, farm givens |
| `TOTAL_BEDS` | 64 | beds | Case scenario, farm givens |
| `FIXED_COST` | 20000 | USD per season | Case scenario, farm givens |
| `TOM_CAP` | 20 | beds | Case scenario, crop table |
| `CAR_CAP` | 20 | beds | Case scenario, crop table |
| `MES_CAP` | 30 | beds | Case scenario, crop table |
| `TOM_PRICE` | 8800 | USD per bed | Case scenario, crop table |
| `CAR_PRICE` | 2094 | USD per bed | Case scenario, crop table |
| `MES_PRICE` | 2700 | USD per bed | Case scenario, crop table |
| `TOM_HRS_PER_BED` | 2.5 | field hours per week per bed | Case scenario, crop table |
| `CAR_HRS_PER_BED` | `2.5/3` | field hours per week per bed | Case scenario, crop table; displayed 0.833 is rounded |
| `MES_HRS_PER_BED` | `2.5/2` | field hours per week per bed | Case scenario, crop table; displayed 1.25 |
| `TOM_FERT` | 880 | USD per bed | Case scenario, crop table |
| `CAR_FERT` | 440 | USD per bed | Case scenario, crop table |
| `MES_FERT` | 880 | USD per bed | Case scenario, crop table |
| `TOM_DIM` | 10% | decimal rate | Case scenario, crop table |
| `CAR_DIM` | 2.5% | decimal rate | Case scenario, crop table |
| `MES_DIM` | 1.25% | decimal rate | Case scenario, crop table |
| `FARM_PAID_HRS` | 1440 | paid hours per season | Case scenario: 40 hours/week × 36 weeks |
| `FARM_FIELD_HRS` | 720 | field hours per season | Case scenario: 1440 × 50% |
| `FARM_PAY` | 50000 | USD per season | Case scenario, farm givens |
| `FARM_RATE` | `50000/1440` | USD per labor hour | Derived from case givens; do not hardcode rounded 34.72 |
| `TEMP_PAY` | 25000 | USD per worker per season | Case scenario, farm givens |
| `TEMP_HRS` | 1440 | field hours per temporary worker per season | Case scenario: 40 × 36 |
| `TEMP_RATE` | `25000/1440` | USD per labor hour | Derived from case givens; do not hardcode rounded 17.36 |
| `TEMP_MAX` | 4 | workers | Case scenario, farm givens |

## Structure

- **Inputs**: source givens, derived hourly rates, and decision-variable bed counts.
- **Model**: decision variables for tomato, carrot, and mesclun beds; crop labor hours; total labor; farmer/temporary labor split; revenue; fertilizer; labor cost; fixed cost; and seasonal profit.
- **Marginal Cost**: standalone marginal-cost schedule for each crop from bed 1 through its cap.
- **Checks**: hand calculation at one tomato bed, labor capacity, bed total and caps, and published optimum/profit acceptance checks.

## Calculation logic

For each crop, labor hours for `q` beds over the season:

`LABOR_HRS(q, HRS_PER_BED, DIM_PCT) = q * HRS_PER_BED * SEASON_WEEKS * (1 + DIM_PCT)^q`

Crop labor:
- `TOM_LABOR_HRS = LABOR_HRS(TOM_BEDS, TOM_HRS_PER_BED, TOM_DIM)`
- `CAR_LABOR_HRS = LABOR_HRS(CAR_BEDS, CAR_HRS_PER_BED, CAR_DIM)`
- `MES_LABOR_HRS = LABOR_HRS(MES_BEDS, MES_HRS_PER_BED, MES_DIM)`
- `TOTAL_LABOR_HRS = TOM_LABOR_HRS + CAR_LABOR_HRS + MES_LABOR_HRS`

Labor costing uses the farmer's own field hours first, then temporary labor:
- `FARM_HOURS_USED = MIN(TOTAL_LABOR_HRS, FARM_FIELD_HRS)`
- `TEMP_HOURS_USED = MAX(0, TOTAL_LABOR_HRS - FARM_FIELD_HRS)`
- `TEMP_WORKERS_REQUIRED = TEMP_HOURS_USED / TEMP_HRS`
- `LABOR_COST = FARM_HOURS_USED * FARM_RATE + TEMP_HOURS_USED * TEMP_RATE`
- `BLENDED_LABOR_RATE = LABOR_COST / TOTAL_LABOR_HRS` when total hours are positive.

Crop economics:
- `TOTAL_REVENUE = TOM_BEDS*TOM_PRICE + CAR_BEDS*CAR_PRICE + MES_BEDS*MES_PRICE`
- `FERTILIZER_COST = TOM_BEDS*TOM_FERT + CAR_BEDS*CAR_FERT + MES_BEDS*MES_FERT`
- `SEASON_PROFIT = TOTAL_REVENUE - FERTILIZER_COST - LABOR_COST - FIXED_COST`

Standalone marginal cost for bed `q` of a crop:
- `INCREMENTAL_HOURS(q) = LABOR_HRS(q) - LABOR_HRS(q-1)`, with `LABOR_HRS(0)=0`.
- `STANDALONE_MC(q) = FERTILIZER_PER_BED + INCREMENTAL_HOURS(q) * TEMP_RATE`.
The standalone schedule uses the temporary labor rate as the marginal labor rate, consistent with the published standalone P≈MC check points. The farm-level profit calculation separately applies the farmer-first blended labor convention.

## Conventions

1. The farmer's 720 field hours are consumed before any temporary-worker hours.
2. Temporary workers supply up to 1,440 hours each, with no more than four workers; feasibility requires `TEMP_WORKERS_REQUIRED <= 4`.
3. The profit-and-loss calculation allocates total labor cost using the farm-level farmer-first/temporary-second split. The labor split is not assigned separately to each crop.
4. Temporary labor is costed by hours consumed, not by paying for an entire worker-season when fewer than 1,440 hours are used.
5. Bed counts are nonnegative integers. Total planted beds may be less than 64; the model must not force all beds to be used.
6. The season is 36 weeks. Derived rates and hours-per-bed values are calculated from the underlying givens, not entered as rounded display values.
7. Fixed seasonal cost is subtracted once from total seasonal profit.
8. Marginal-cost schedules are standalone crop schedules. The model's farm-level profit uses aggregate labor hours and the farmer-first labor allocation.

## Validation rules

All tolerances are explicit:
- Tomato one-bed hand check: `1 * 2.5 * 36 * 1.10 = 99.0` hours; absolute difference must be no more than `0.01` hour.
- Feasibility: total beds `<=64`; tomato beds `<=20`; carrot beds `<=20`; mesclun beds `<=30`; temporary workers required `<=4`; all bed counts are nonnegative integers.
- The total labor hours must be no more than `720 + 4*1440 = 6480`.
- Published optimum acceptance: 10 tomato, 20 carrot, 30 mesclun beds.
- Published seasonal-profit acceptance: absolute difference from `$42,762` no more than `$5`.
- Standalone P≈MC crossing checks: tomatoes around 10 beds, carrots around 10 beds, mesclun around 6 beds. These are approximate schedule checks, not exact equality tests.
- Every calculated workbook cell must contain a formula; no `#REF!`, `#DIV/0!`, `#NAME?`, or other formula errors.
- Validation check cells must show PASS when their conditions are satisfied.

## Outputs

The model reports optimal bed counts by crop; total beds planted; crop-specific and total labor hours; farmer hours used; temporary hours and workers required; total revenue; fertilizer cost; labor cost; fixed cost; seasonal profit; blended labor rate; and standalone marginal-cost schedules by crop.

## Audit findings

- **Hand calculation (`q = 1` tomato labor):** Verified `1 * 2.5 * 36 * 1.10 = 99.00` hours in `Checks!B5` (`PASS`, within `±0.01` hr tolerance); catches any dropped `(1 + dim%)^q` diminishing-returns exponent.
- **Formula & named-range audit:** Confirmed all 38 named ranges exist and every calculated cell across `Model`, `Marginal Cost`, and `Checks` uses dynamic formulas with zero `#REF!`, `#DIV/0!`, or `#NAME?` errors; catches hardcoded outputs that fail to update when inputs change.
- **Solver & acceptance criteria check:** When running GRG Nonlinear from `0/0/0` in desktop Excel, Solver flagged a trial-point evaluation error in `Model!B4`/`Model!B22` due to nonconvexity in the exponential labor function. Evaluated the integer optimum (`10` tomato, `20` carrot, `30` mesclun beds; `60` total beds; `3.16` temporary workers `<= 4`) directly in the workbook, confirming seasonal profit of `$42,761.66` (within `$5` of `$42,762`) and all `Checks` cells passing.
- **Marginal-cost dip noted:** Located the standalone tomato marginal-cost dip around bed 6 (noted for Stage 3 analysis).
