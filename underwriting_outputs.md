# Flagstone underwriting outputs

## Key assumptions
- Ask price: $449,900
- ARV range used for flip tests: $635,000 conservative / $660,000 base / $685,000 strong
- Rehab range: $45,000 light / $70,000 base / $95,000 heavy
- DSCR terms: 25% down, 8.25% fixed, 30-year amortization, 1 point
- Hard money terms: 10% down, 12% interest-only, 2 points, 12-month assumption
- Annual taxes from BCAD estimate: $7,889; insurance assumed $2,500; HOA assumed $0
- LTR rent scenarios: $2,900 / $3,250 / $3,600 per month
- STR scenarios: ADR/OCC = $230 @50%, $260 @58%, $285 @65%

## Flip summary
- at_ask_base_arv: {'purchase': 449900, 'arv': 660000, 'rehab': 70000, 'profit': 54003.0, 'margin': 0.082}
- at_395k_base_arv: {'purchase': 395000, 'arv': 660000, 'rehab': 70000, 'profit': 110550.0, 'margin': 0.168}
- at_375k_conservative_arv: {'purchase': 375000, 'arv': 635000, 'rehab': 70000, 'profit': 108900.0, 'margin': 0.171}
- mao_15pct_base_arv_70k_rehab: 406213.59
- mao_12pct_base_arv_70k_rehab: 425436.89

## LTR DSCR snapshots
- conservative: {"ask": {"purchase": 449900, "rehab": 45000, "loan": 337425.0, "monthly_debt": 2534.96, "cash_to_close": 174346.25, "monthly_noi": 1512.25, "dscr": 0.6}, "negotiated_395k": {"purchase": 395000, "rehab": 45000, "loan": 296250.0, "monthly_debt": 2225.63, "cash_to_close": 158562.5, "monthly_noi": 1512.25, "dscr": 0.68}, "negotiated_375k": {"purchase": 375000, "rehab": 45000, "loan": 281250.0, "monthly_debt": 2112.94, "cash_to_close": 152812.5, "monthly_noi": 1512.25, "dscr": 0.72}, "rent": 2900}
- base: {"ask": {"purchase": 449900, "rehab": 45000, "loan": 337425.0, "monthly_debt": 2534.96, "cash_to_close": 174346.25, "monthly_noi": 1799.25, "dscr": 0.71}, "negotiated_395k": {"purchase": 395000, "rehab": 45000, "loan": 296250.0, "monthly_debt": 2225.63, "cash_to_close": 158562.5, "monthly_noi": 1799.25, "dscr": 0.81}, "negotiated_375k": {"purchase": 375000, "rehab": 45000, "loan": 281250.0, "monthly_debt": 2112.94, "cash_to_close": 152812.5, "monthly_noi": 1799.25, "dscr": 0.85}, "rent": 3250}
- strong: {"ask": {"purchase": 449900, "rehab": 45000, "loan": 337425.0, "monthly_debt": 2534.96, "cash_to_close": 174346.25, "monthly_noi": 2086.25, "dscr": 0.82}, "negotiated_395k": {"purchase": 395000, "rehab": 45000, "loan": 296250.0, "monthly_debt": 2225.63, "cash_to_close": 158562.5, "monthly_noi": 2086.25, "dscr": 0.94}, "negotiated_375k": {"purchase": 375000, "rehab": 45000, "loan": 281250.0, "monthly_debt": 2112.94, "cash_to_close": 152812.5, "monthly_noi": 2086.25, "dscr": 0.99}, "rent": 3600}

## STR DSCR snapshots
- conservative: {"gross_annual": 41975.0, "annual_noi": 15215.75, "ask": {"purchase": 449900, "rehab": 45000, "loan": 337425.0, "monthly_debt": 2534.96, "cash_to_close": 174346.25, "monthly_noi": 1267.98, "dscr": 0.5}, "negotiated_395k": {"purchase": 395000, "rehab": 45000, "loan": 296250.0, "monthly_debt": 2225.63, "cash_to_close": 158562.5, "monthly_noi": 1267.98, "dscr": 0.57}, "negotiated_375k": {"purchase": 375000, "rehab": 45000, "loan": 281250.0, "monthly_debt": 2112.94, "cash_to_close": 152812.5, "monthly_noi": 1267.98, "dscr": 0.6}}
- base: {"gross_annual": 55042.0, "annual_noi": 23186.62, "ask": {"purchase": 449900, "rehab": 45000, "loan": 337425.0, "monthly_debt": 2534.96, "cash_to_close": 174346.25, "monthly_noi": 1932.22, "dscr": 0.76}, "negotiated_395k": {"purchase": 395000, "rehab": 45000, "loan": 296250.0, "monthly_debt": 2225.63, "cash_to_close": 158562.5, "monthly_noi": 1932.22, "dscr": 0.87}, "negotiated_375k": {"purchase": 375000, "rehab": 45000, "loan": 281250.0, "monthly_debt": 2112.94, "cash_to_close": 152812.5, "monthly_noi": 1932.22, "dscr": 0.91}}
- strong: {"gross_annual": 67616.25, "annual_noi": 30856.91, "ask": {"purchase": 449900, "rehab": 45000, "loan": 337425.0, "monthly_debt": 2534.96, "cash_to_close": 174346.25, "monthly_noi": 2571.41, "dscr": 1.01}, "negotiated_395k": {"purchase": 395000, "rehab": 45000, "loan": 296250.0, "monthly_debt": 2225.63, "cash_to_close": 158562.5, "monthly_noi": 2571.41, "dscr": 1.16}, "negotiated_375k": {"purchase": 375000, "rehab": 45000, "loan": 281250.0, "monthly_debt": 2112.94, "cash_to_close": 152812.5, "monthly_noi": 2571.41, "dscr": 1.22}}

## Hard money snapshots
- purchase 449900: {"purchase": 449900, "rehab": 70000, "loan": 404910.0, "monthly_interest_only": 4049.1, "cash_to_close": 136585.2, "carry_6m": 24294.6, "ltv_on_exit_value": 0.61}
- purchase 395000: {"purchase": 395000, "rehab": 70000, "loan": 355500.0, "monthly_interest_only": 3555.0, "cash_to_close": 128460.0, "carry_6m": 21330.0, "ltv_on_exit_value": 0.54}
- purchase 375000: {"purchase": 375000, "rehab": 70000, "loan": 337500.0, "monthly_interest_only": 3375.0, "cash_to_close": 125500.0, "carry_6m": 20250.0, "ltv_on_exit_value": 0.51}