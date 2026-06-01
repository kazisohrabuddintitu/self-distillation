# Evaluation: qwen3-4b-text2sql-selfdistill-haiku-sftv4-v1_20260519_1218_eval

- **Model**: unsloth/Qwen3-4B
- **Few-shot**: 0
- **Precision**: float16
- **Date**: 2026-05-19 14:24
- **DB**: postgresql://text2sql:text2sql@localhost:5433/manufact
- **Eval samples**: 141

## Results

| Metric | Value |
|--------|-------|
| Correct format (<sql>) | 141/141 (100.0%) |
| SQL executable | 122/141 (86.5%) |
| With results (PASS) | 113/141 (80.1%) |
| Empty results | 9 |
| SQL errors (FAIL) | 19 |

## By Difficulty

| Difficulty | Total | PASS | FAIL | Exec % | Pass % | Format % |
|------------|-------|------|------|--------|--------|----------|
| easy | 46 | 38 | 7 | 84.8% | 82.6% | 100% |
| medium | 63 | 50 | 7 | 88.9% | 79.4% | 100% |
| hard | 32 | 25 | 5 | 84.4% | 78.1% | 100% |

## By Persona

| Persona | Total | Pass % | Exec % |
|---------|-------|--------|--------|
| customer_analyst | 18 | 88.9% | 94.4% |
| line_supervisor | 31 | 80.6% | 87.1% |
| maintenance_engineer | 18 | 83.3% | 88.9% |
| production_manager | 31 | 77.4% | 83.9% |
| quality_specialist | 25 | 72.0% | 84.0% |
| reel_operator | 18 | 83.3% | 83.3% |

## Errors

| Type | Count |
|------|-------|
| other | 7 |
| syntax_error | 6 |
| column_hallucination | 6 |
