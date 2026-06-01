# Evaluation: qwen3-4b-text2sql-selfdistill-haiku-questions-v1_20260519_1217_eval

- **Model**: unsloth/Qwen3-4B
- **Few-shot**: 0
- **Precision**: float16
- **Date**: 2026-05-19 14:24
- **DB**: postgresql://text2sql:text2sql@localhost:5433/manufact
- **Eval samples**: 141

## Results

| Metric | Value |
|--------|-------|
| Correct format (<sql>) | 87/141 (61.7%) |
| SQL executable | 60/141 (42.6%) |
| With results (PASS) | 57/141 (40.4%) |
| Empty results | 3 |
| SQL errors (FAIL) | 73 |
| No SQL extracted | 8 |

## By Difficulty

| Difficulty | Total | PASS | FAIL | Exec % | Pass % | Format % |
|------------|-------|------|------|--------|--------|----------|
| easy | 46 | 27 | 18 | 58.7% | 58.7% | 83% |
| medium | 63 | 20 | 38 | 34.9% | 31.7% | 59% |
| hard | 32 | 10 | 17 | 34.4% | 31.2% | 38% |

## By Persona

| Persona | Total | Pass % | Exec % |
|---------|-------|--------|--------|
| customer_analyst | 18 | 50.0% | 50.0% |
| line_supervisor | 31 | 51.6% | 54.8% |
| maintenance_engineer | 18 | 27.8% | 33.3% |
| production_manager | 31 | 25.8% | 25.8% |
| quality_specialist | 25 | 36.0% | 36.0% |
| reel_operator | 18 | 55.6% | 61.1% |

## Errors

| Type | Count |
|------|-------|
| syntax_error | 49 |
| other | 20 |
| column_hallucination | 4 |
