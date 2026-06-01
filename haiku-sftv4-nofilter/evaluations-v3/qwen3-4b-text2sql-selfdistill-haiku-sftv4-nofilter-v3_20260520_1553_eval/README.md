# Evaluation: qwen3-4b-text2sql-selfdistill-haiku-sftv4-nofilter-v3_20260520_1553_eval

- **Model**: ./merged_v2
- **Few-shot**: 0
- **Precision**: float16
- **Date**: 2026-05-20 18:00
- **DB**: postgresql://text2sql:text2sql@localhost:5433/manufact
- **Eval samples**: 141

## Results

| Metric | Value |
|--------|-------|
| Correct format (<sql>) | 98/141 (69.5%) |
| SQL executable | 72/141 (51.1%) |
| With results (PASS) | 61/141 (43.3%) |
| Empty results | 11 |
| SQL errors (FAIL) | 65 |
| No SQL extracted | 4 |

## By Difficulty

| Difficulty | Total | PASS | FAIL | Exec % | Pass % | Format % |
|------------|-------|------|------|--------|--------|----------|
| easy | 46 | 27 | 11 | 71.7% | 58.7% | 87% |
| medium | 63 | 29 | 30 | 50.8% | 46.0% | 71% |
| hard | 32 | 5 | 24 | 21.9% | 15.6% | 41% |

## By Persona

| Persona | Total | Pass % | Exec % |
|---------|-------|--------|--------|
| customer_analyst | 18 | 38.9% | 44.4% |
| line_supervisor | 31 | 54.8% | 61.3% |
| maintenance_engineer | 18 | 22.2% | 27.8% |
| production_manager | 31 | 38.7% | 51.6% |
| quality_specialist | 25 | 40.0% | 52.0% |
| reel_operator | 18 | 61.1% | 61.1% |

## Errors

| Type | Count |
|------|-------|
| syntax_error | 42 |
| other | 16 |
| column_hallucination | 7 |
