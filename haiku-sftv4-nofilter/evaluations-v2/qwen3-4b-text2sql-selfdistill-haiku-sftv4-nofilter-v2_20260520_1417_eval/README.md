# Evaluation: qwen3-4b-text2sql-selfdistill-haiku-sftv4-nofilter-v2_20260520_1417_eval

- **Model**: ./merged_v1
- **Few-shot**: 0
- **Precision**: float16
- **Date**: 2026-05-20 16:25
- **DB**: postgresql://text2sql:text2sql@localhost:5433/manufact
- **Eval samples**: 141

## Results

| Metric | Value |
|--------|-------|
| Correct format (<sql>) | 139/141 (98.6%) |
| SQL executable | 103/141 (73.0%) |
| With results (PASS) | 96/141 (68.1%) |
| Empty results | 7 |
| SQL errors (FAIL) | 38 |

## By Difficulty

| Difficulty | Total | PASS | FAIL | Exec % | Pass % | Format % |
|------------|-------|------|------|--------|--------|----------|
| easy | 46 | 38 | 7 | 84.8% | 82.6% | 100% |
| medium | 63 | 42 | 17 | 73.0% | 66.7% | 98% |
| hard | 32 | 16 | 14 | 56.2% | 50.0% | 97% |

## By Persona

| Persona | Total | Pass % | Exec % |
|---------|-------|--------|--------|
| customer_analyst | 18 | 72.2% | 77.8% |
| line_supervisor | 31 | 71.0% | 80.6% |
| maintenance_engineer | 18 | 55.6% | 61.1% |
| production_manager | 31 | 64.5% | 67.7% |
| quality_specialist | 25 | 68.0% | 72.0% |
| reel_operator | 18 | 77.8% | 77.8% |

## Errors

| Type | Count |
|------|-------|
| other | 17 |
| column_hallucination | 13 |
| syntax_error | 8 |
