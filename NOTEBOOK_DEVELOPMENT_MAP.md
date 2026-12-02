# Notebook development map

Purpose: replicate the existing engine in `waterfall.py` through eight notebooks in `notebooks/`, moving from plain functions to an object-oriented design while keeping every financial assumption, rule, and numerical result exactly as it is. The existing engine stays unchanged and is the oracle for every validation.

## 1. What exists today

| File | Content |
|---|---|
| `waterfall.py` | `DEAL` dict (lines 11-26), `SCENARIOS` dict (lines 29-35), `run_pool` (line 38), `run_waterfall` (line 95), `summarize_tranches` (line 195), `break_even_cdr` (line 218). Plain functions, for-loops over months, pandas DataFrames. No classes. |
| `test_waterfall.py` | Three pytest functions: cash in equals cash out in every scenario; no balance is ever negative; CPR 0 and CDR 0 gives a month-1 payment of 665,302.50, no write-down, every tranche repaid in full. |
| `01_how_the_deal_works.ipynb` | Base scenario. Pool month 1 by hand, then `run_pool`; waterfall month 1 by hand, then `run_waterfall`; coverage tests switched on; combined scenario shown for the tests. Charts: pool balance, tranche balances, OC ratio against trigger. |
| `02_stress_results.ipynb` | Five scenarios, tests off and on; total loss by scenario; headline table; break-even CDR table; headline chart saved as `results.png`; `combined_scenario.xlsx` written. |
| `combined_scenario.xlsx` | One sheet, 366 rows, 37 columns: every pool and waterfall column for the combined scenario with tests on. |
| `results.png` | Write-down by tranche and scenario, tests off next to tests on. |
| `README.md` | Headline table, break-even table, three findings, deal, rules, how to run, limitations. |

Dependencies: Python 3.12, pandas, NumPy, matplotlib, openpyxl, pytest. No external data.

## 2. Financial assumptions that must be preserved

Inputs (all illustrative, from `DEAL` and `SCENARIOS`):

- Pool 100,000,000, one representative level-pay loan, coupon 7.00%, term 360 months, servicing fee 0.50% a year on the beginning pool balance, recovery lag 6 months.
- Class A 80,000,000 at 5.00%; class B 10,000,000 at 5.75%; class C 6,000,000 at 6.50%; residual 4,000,000, no coupon.
- OC trigger 1.08; IC trigger 1.25.
- Scenarios (CPR / CDR / severity): base 0.10 / 0.01 / 0.35; high_default 0.10 / 0.03 / 0.35; high_severity 0.10 / 0.01 / 0.55; slow_prepay 0.05 / 0.01 / 0.35; combined 0.05 / 0.03 / 0.55.

Pool rules (`run_pool`, each month in this order):

1. SMM = 1 - (1 - CPR)^(1/12); MDR = 1 - (1 - CDR)^(1/12).
2. defaults = beginning balance x MDR.
3. interest = (beginning balance - defaults) x coupon / 12.
4. scheduled principal = level payment on the surviving balance over the remaining term, minus interest; zero once the remaining term is zero.
5. prepayment = (surviving balance - scheduled principal) x SMM.
6. loss = defaults x severity, booked in the default month; recovery = defaults x (1 - severity), received as cash `recovery_lag_months` later; `recoveries_pending` is the running total booked but not yet received.
7. ending balance = beginning - defaults - scheduled principal - prepayment.
8. The loop runs `pool_term_months + recovery_lag_months` = 366 months.

Waterfall rules (`run_waterfall`, each month in this order):

1. Servicing fee = min(beginning pool balance x fee rate / 12, pool interest).
2. A interest due = A balance x coupon / 12, paid from the interest cash left; unpaid part is a shortfall, not carried forward. Same for B.
3. Coverage tests after B interest, on beginning-of-month balances: OC = (beginning pool balance + recoveries pending at the start of the month) / (A + B); IC = (pool interest - servicing fee) / (A interest due + B interest due). Both pass when A + B is zero (ratios recorded as NaN). Ratios are computed and recorded whether tests are on or off.
4. If tests are on and either fails: all interest cash left after B is redirected to principal; C interest paid is zero and C records a shortfall; residual interest is zero. Otherwise C interest, then the rest to the residual.
5. Principal cash = scheduled principal + prepayment + recovery received + redirected interest; paid to A, then B, then C, then the residual, each up to its balance.
6. Write-down after principal: collateral = ending pool balance + recoveries pending (end of month); excess = max(A + B + C - collateral, 0), written down from C, then B, then A.
7. The residual is not tracked as a balance; it is reported through `residual_interest` and `residual_principal` cash.

Results rules:

- `summarize_tranches`: write-down % = 100 x write-down / original balance; WAL in years = sum(month x principal paid) / sum(principal paid) / 12, from principal cash actually received; NaN when no principal was received; interest shortfall summed.
- `break_even_cdr`: CDR from 0.0% in 0.1% steps up to 100%, CPR and severity at base, first CDR whose summed write-down for the tranche exceeds 0.01; returns None if none is found.
- Tolerances used by the tests: cash balance within 0.01 per month; balances above -0.005; totals within 0.01.

## 3. Notebook scope and mapping

| Notebook | Scope | Existing source to replicate | Proposed classes |
|---|---|---|---|
| N01 Capital Structure | Tranches, residual, triggers | `DEAL` tranche and trigger fields; `summarize_tranches` indexing by `tranche + "_balance"` | `Tranche(name, balance, coupon)`, `CapitalStructure(tranches, residual_balance, oc_trigger, ic_trigger)` |
| N02 Collateral Contracts | Level-pay loan, servicing fee | `DEAL` pool fields; level-pay block of `run_pool`; servicing fee block of `run_waterfall` | `LevelPayLoan(balance, coupon, term_months)` with `monthly_rate`, `level_payment(balance, remaining_term)`, `scheduled_principal(balance, remaining_term)`; `ServicingFee(rate)` |
| N03 Credit Risk | CPR to SMM, CDR to MDR, severity, recovery lag, scenarios | `SCENARIOS`; smm, mdr, defaults, loss, recovery and `recoveries_pending` logic of `run_pool` | `CreditAssumptions(cpr, cdr, severity, recovery_lag_months)` with `smm`, `mdr`; `Scenario(name, credit_assumptions)` and a scenario catalogue equal to `SCENARIOS` |
| N04 Collateral Cash Flows | The monthly pool loop | `run_pool` as a whole | `CollateralPool(loan, credit_assumptions)` with `run()` returning the same DataFrame as `run_pool` |
| N05 Waterfall Engine | The monthly payment rules, coverage tests, write-down, tranche summary | `run_waterfall` as a whole; `summarize_tranches` | `CoverageTests(oc_trigger, ic_trigger)` with `evaluate(...)`; `Waterfall(capital_structure, servicing_fee, coverage_tests, tests_on)` with `run(pool_cash_flows)` returning the same DataFrame as `run_waterfall`; `TrancheSummary` producing the same DataFrame as `summarize_tranches` |
| N06 Stress Testing and Rating Analytics | Scenario runs, headline table, break-even CDR, headline chart | `02_stress_results.ipynb` loop and table cells; `break_even_cdr` | `StressRunner(deal_objects, scenarios)` producing the headline table; `BreakEvenSearch(tranche, tests_on)` reproducing `break_even_cdr` |
| N07 Model Validation | Tests and regression checks | `test_waterfall.py`; by-hand comparison cells of notebook 01 | `EngineValidator` holding the three existing checks plus DataFrame-equality checks against the four existing functions |
| N08 Integrated Engine | End-to-end model and deliverables | `02_stress_results.ipynb`, README results, `results.png`, `combined_scenario.xlsx` | `SecuritizationModel(deal, scenarios)` composing N01 to N06 and exposing `headline_table()`, `break_even_table()`, `save_results_png()`, `save_trace_xlsx()` |

Class names are proposals. Attribute and column names should stay identical to the existing variable and column names (for example `a_interest_paid`, `recoveries_pending`, `oc_ratio`, `tests_pass`) so the by-hand cells of notebook 01 and the Excel trace remain readable against the new code.

### N06 note on rating analytics

The existing engine contains no rating-agency criteria (see README, Limitations). The only rating-style analytic that exists is break-even CDR. N06 replicates the stress runs and the break-even search only; no rating model, loss curve, or additional scenario is to be introduced.

## 4. Dependencies between notebooks

```
N01 Capital Structure ----------------------------\
N02 Collateral Contracts --\                       \
                            >-- N04 Collateral Cash Flows --> N05 Waterfall Engine --> N06 Stress Testing
N03 Credit Risk -----------/                                        |                        |
                                                                    v                        v
                                                  N07 Model Validation (validates N04, N05, N06)
                                                                    |
                                                                    v
                                                  N08 Integrated Engine (composes N01 to N06, runs N07)
```

- N04 needs N02 and N03. N05 needs N01 and N04. N06 needs N05. N07 needs N04, N05 and N06. N08 needs all of them.
- Every notebook imports the existing `waterfall.py` for its validation section; the new classes must never be imported by `waterfall.py`.

## 5. Existing numerical benchmarks to reproduce

Base scenario (CPR 0.10, CDR 0.01, severity 0.35):

| Quantity | Value | Source |
|---|---|---|
| SMM / MDR | 0.008742 / 0.000837 | notebook 01 |
| Month-1 defaults / interest | 83,717.74 / 582,844.98 | notebook 01 |
| Month-1 level payment / scheduled principal | 664,745.52 / 81,900.54 | notebook 01 |
| Month-1 prepayment | 872,713.32 | notebook 01 |
| Month-1 loss / recovery / ending balance | 29,301.21 / 54,416.53 / 98,961,668.40 | notebook 01 |
| Life totals: interest, scheduled, prepayment, defaults, loss, recovery received | 51,179,997.16; 16,092,976.98; 76,555,714.12; 7,351,308.90; 2,572,958.11; 4,778,350.78 | notebook 01 |
| Pool rows | 366, ending balance 0.00 at month 360 | notebook 01 |
| Month-1 waterfall: fee, A interest, B interest, OC, IC, C interest, residual interest | 41,666.67; 333,333.33; 47,916.67; 1.1111; 1.4195; 32,500.00; 127,428.31 | notebook 01 |
| Month-1 principal cash / A balance after / collateral / write-down | 954,613.86 / 79,045,386.14 / 99,016,084.93 / 0.00 | notebook 01 |
| WAL A / B / C (years) | 4.92 / 15.44 / 21.60 | notebook 01, README |
| Failed test months, tests on | 0 | notebook 01 |

Combined scenario (CPR 0.05, CDR 0.03, severity 0.55):

| Quantity | Value | Source |
|---|---|---|
| Total pool loss | 15,475,524.57 | notebook 02 |
| Tests on: failed months / first failed month / interest redirected | 142 / 37 / 5,853,478 | notebook 01 |
| Write-down % A / B / C, tests off | 0.00 / 54.76 / 100.00 | notebook 02, README |
| Write-down % A / B / C, tests on | 0.00 / 0.00 / 93.70 | notebook 02, README |
| Tests on, class C: principal paid / write-down / WAL / interest shortfall | 377,953.14 / 5,622,046.86 / 29.77 / 1,808,958.88 | notebook 02 |
| Excel trace shape | 366 rows x 37 columns | notebook 02 |

Total pool loss by scenario: base 2,572,958.11; high_default 6,879,827.87; high_severity 4,043,219.89; slow_prepay 3,826,921.69; combined 15,475,524.57.

Headline table (write-down % and WAL years; tests off and on are identical except in combined):

| scenario | tests | A wd % | A WAL | B wd % | B WAL | C wd % | C WAL |
|---|---|---:|---:|---:|---:|---:|---:|
| base | off / on | 0.00 | 4.92 | 0.00 | 15.44 | 0.00 | 21.60 |
| high_default | off / on | 0.00 | 4.68 | 0.00 | 16.14 | 48.00 | 24.30 |
| high_severity | off / on | 0.00 | 5.05 | 0.00 | 16.22 | 0.72 | 23.67 |
| slow_prepay | off / on | 0.00 | 8.25 | 0.00 | 22.83 | 0.00 | 27.72 |
| combined | off | 0.00 | 8.62 | 54.76 | 27.21 | 100.00 | NaN |
| combined | on | 0.00 | 7.67 | 0.00 | 24.24 | 93.70 | 29.77 |

Break-even CDR (tests off / tests on): A 14.6% / 19.1%; B 4.8% / 7.5%; C 1.7% / 1.7%.

Test benchmark: with CPR 0 and CDR 0 the month-1 pool payment is 665,302.50, no class is written down, and A, B, C and the residual receive 80,000,000, 10,000,000, 6,000,000 and 4,000,000 of principal.

Validation standard for every notebook: the new engine's DataFrames equal the existing functions' DataFrames for all five scenarios, tests off and on, within the tolerances in section 2; the headline and break-even tables match to the printed precision.

## 6. Proposed object-oriented architecture

```
CapitalStructure            (N01)  tranches A, B, C; residual_balance; oc_trigger; ic_trigger
  Tranche                   (N01)  name, balance, coupon
LevelPayLoan                (N02)  balance, coupon, term_months; level_payment(); scheduled_principal()
ServicingFee                (N02)  rate; amount(beginning_balance, pool_interest)
CreditAssumptions           (N03)  cpr, cdr, severity, recovery_lag_months; smm; mdr
Scenario                    (N03)  name + CreditAssumptions; catalogue equal to SCENARIOS
CollateralPool              (N04)  LevelPayLoan + CreditAssumptions; run() -> pool DataFrame
CoverageTests               (N05)  oc_trigger, ic_trigger; evaluate() -> oc_ratio, ic_ratio, tests_pass
Waterfall                   (N05)  CapitalStructure + ServicingFee + CoverageTests + tests_on; run(pool) -> waterfall DataFrame
TrancheSummary              (N05)  summarize(waterfall) -> summary DataFrame
StressRunner                (N06)  scenarios x tests_on -> headline table
BreakEvenSearch             (N06)  tranche, tests_on -> break-even CDR
EngineValidator             (N07)  three existing checks + regression against waterfall.py
SecuritizationModel         (N08)  composes everything; headline_table(), break_even_table(), save_results_png(), save_trace_xlsx()
```

Design constraints:

- Month loops stay explicit for-loops inside `CollateralPool.run()` and `Waterfall.run()`, mirroring `run_pool` and `run_waterfall` block by block, so the rule comments in `waterfall.py` can be matched line by line.
- State that changes month by month (balances, recoveries pending) lives on the object that owns it; per-month records are still collected into a list of dicts and returned as a DataFrame with the existing column names.
- No new financial functionality: no reserve account, no carried-forward shortfalls, no rating criteria, no extra scenarios, no change to triggers or tolerances.
- `waterfall.py`, `test_waterfall.py`, both existing notebooks, `results.png`, `combined_scenario.xlsx` and `README.md` are not modified. New outputs from the notebooks, if any, are written under `notebooks/`.
