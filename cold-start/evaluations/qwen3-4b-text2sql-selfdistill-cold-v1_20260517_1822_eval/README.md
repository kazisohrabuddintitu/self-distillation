# Evaluation: qwen3-4b-text2sql-selfdistill-cold-v1_20260517_1822_eval

- **Model**: unsloth/Qwen3-4B
- **Few-shot**: 0
- **Precision**: float16
- **Date**: 2026-05-17 20:35
- **DB**: postgresql://text2sql:text2sql@localhost:5433/manufact
- **Eval samples**: 141

## Results

| Metric | Value |
|--------|-------|
| Correct format (<sql>) | 73/141 (51.8%) |
| SQL executable | 55/141 (39.0%) |
| With results (PASS) | 52/141 (36.9%) |
| Empty results | 3 |
| SQL errors (FAIL) | 81 |
| No SQL extracted | 5 |

## By Difficulty

| Difficulty | Total | PASS | FAIL | Exec % | Pass % | Format % |
|------------|-------|------|------|--------|--------|----------|
| easy | 46 | 24 | 19 | 54.3% | 52.2% | 65% |
| medium | 63 | 24 | 37 | 38.1% | 38.1% | 57% |
| hard | 32 | 4 | 25 | 18.8% | 12.5% | 22% |

## By Persona

| Persona | Total | Pass % | Exec % |
|---------|-------|--------|--------|
| customer_analyst | 18 | 33.3% | 33.3% |
| line_supervisor | 31 | 48.4% | 51.6% |
| maintenance_engineer | 18 | 22.2% | 22.2% |
| production_manager | 31 | 35.5% | 38.7% |
| quality_specialist | 25 | 20.0% | 24.0% |
| reel_operator | 18 | 61.1% | 61.1% |

## Errors

| Type | Count |
|------|-------|
| syntax_error | 60 |
| other | 18 |
| column_hallucination | 3 |
