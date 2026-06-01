# Evaluation: qwen3-4b-text2sql-selfdistill-warm-v1_20260517_1853_eval

- **Model**: unsloth/Qwen3-4B
- **Few-shot**: 0
- **Precision**: float16
- **Date**: 2026-05-17 21:05
- **DB**: postgresql://text2sql:text2sql@localhost:5433/manufact
- **Eval samples**: 141

## Results

| Metric | Value |
|--------|-------|
| Correct format (<sql>) | 141/141 (100.0%) |
| SQL executable | 110/141 (78.0%) |
| With results (PASS) | 101/141 (71.6%) |
| Empty results | 9 |
| SQL errors (FAIL) | 31 |

## By Difficulty

| Difficulty | Total | PASS | FAIL | Exec % | Pass % | Format % |
|------------|-------|------|------|--------|--------|----------|
| easy | 46 | 41 | 4 | 91.3% | 89.1% | 100% |
| medium | 63 | 45 | 16 | 74.6% | 71.4% | 100% |
| hard | 32 | 15 | 11 | 65.6% | 46.9% | 100% |

## By Persona

| Persona | Total | Pass % | Exec % |
|---------|-------|--------|--------|
| customer_analyst | 18 | 83.3% | 88.9% |
| line_supervisor | 31 | 74.2% | 80.6% |
| maintenance_engineer | 18 | 50.0% | 66.7% |
| production_manager | 31 | 71.0% | 71.0% |
| quality_specialist | 25 | 68.0% | 80.0% |
| reel_operator | 18 | 83.3% | 83.3% |

## Errors

| Type | Count |
|------|-------|
| other | 15 |
| column_hallucination | 11 |
| syntax_error | 5 |
