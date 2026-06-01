# Evaluation: qwen3-4b-text2sql-selfdistill-haiku-base-nofilter-v1_20260519_1519_eval

- **Model**: unsloth/Qwen3-4B
- **Few-shot**: 0
- **Precision**: float16
- **Date**: 2026-05-19 17:24
- **DB**: postgresql://text2sql:text2sql@localhost:5433/manufact
- **Eval samples**: 141

## Results

| Metric | Value |
|--------|-------|
| Correct format (<sql>) | 106/141 (75.2%) |
| SQL executable | 73/141 (51.8%) |
| With results (PASS) | 65/141 (46.1%) |
| Empty results | 8 |
| SQL errors (FAIL) | 62 |
| No SQL extracted | 6 |

## By Difficulty

| Difficulty | Total | PASS | FAIL | Exec % | Pass % | Format % |
|------------|-------|------|------|--------|--------|----------|
| easy | 46 | 26 | 17 | 58.7% | 56.5% | 87% |
| medium | 63 | 29 | 29 | 50.8% | 46.0% | 78% |
| hard | 32 | 10 | 16 | 43.8% | 31.2% | 53% |

## By Persona

| Persona | Total | Pass % | Exec % |
|---------|-------|--------|--------|
| customer_analyst | 18 | 44.4% | 44.4% |
| line_supervisor | 31 | 51.6% | 61.3% |
| maintenance_engineer | 18 | 50.0% | 50.0% |
| production_manager | 31 | 32.3% | 38.7% |
| quality_specialist | 25 | 32.0% | 40.0% |
| reel_operator | 18 | 77.8% | 83.3% |

## Errors

| Type | Count |
|------|-------|
| syntax_error | 35 |
| other | 20 |
| column_hallucination | 7 |
