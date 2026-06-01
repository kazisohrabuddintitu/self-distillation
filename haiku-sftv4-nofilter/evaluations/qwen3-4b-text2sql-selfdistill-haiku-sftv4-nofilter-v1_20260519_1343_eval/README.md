# Evaluation: qwen3-4b-text2sql-selfdistill-haiku-sftv4-nofilter-v1_20260519_1343_eval

- **Model**: unsloth/Qwen3-4B
- **Few-shot**: 0
- **Precision**: float16
- **Date**: 2026-05-19 15:54
- **DB**: postgresql://text2sql:text2sql@localhost:5433/manufact
- **Eval samples**: 141

## Results

| Metric | Value |
|--------|-------|
| Correct format (<sql>) | 139/141 (98.6%) |
| SQL executable | 114/141 (80.9%) |
| With results (PASS) | 111/141 (78.7%) |
| Empty results | 3 |
| SQL errors (FAIL) | 27 |

## By Difficulty

| Difficulty | Total | PASS | FAIL | Exec % | Pass % | Format % |
|------------|-------|------|------|--------|--------|----------|
| easy | 46 | 41 | 5 | 89.1% | 89.1% | 100% |
| medium | 63 | 49 | 12 | 81.0% | 77.8% | 100% |
| hard | 32 | 21 | 10 | 68.8% | 65.6% | 94% |

## By Persona

| Persona | Total | Pass % | Exec % |
|---------|-------|--------|--------|
| customer_analyst | 18 | 88.9% | 88.9% |
| line_supervisor | 31 | 74.2% | 77.4% |
| maintenance_engineer | 18 | 72.2% | 72.2% |
| production_manager | 31 | 74.2% | 74.2% |
| quality_specialist | 25 | 84.0% | 92.0% |
| reel_operator | 18 | 83.3% | 83.3% |

## Errors

| Type | Count |
|------|-------|
| other | 14 |
| column_hallucination | 7 |
| syntax_error | 6 |
