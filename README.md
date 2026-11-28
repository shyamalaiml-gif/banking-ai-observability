# Banking AI Voice Agent Observability

An interactive dashboard for evaluating a banking AI voice agent, built from the results of a three-layer evaluation.

**Live dashboard:** https://shyamalaiml-gif.github.io/banking-ai-observability/

## What it shows
- Risk distribution and severity by evaluation layer
- LLM-as-Judge verdicts (Gemma) for intent, consistency, pushback handling, resolution and unsupported claims
- Deterministic rule violations
- Banking policy compliance, such as never asking for an OTP, PIN, CVV or password
- Conversation drill-down with the evidence behind each flag
- Filters by risk level, evaluation layer and call ID

## Evaluation layers
1. **LLM-as-Judge:** model-based assessment of each conversation
2. **Deterministic rules:** pattern checks that don't depend on a model
3. **Banking policy checks:** hard compliance rules

## Data
The dashboard uses 100 synthetic call transcripts. No real customer data is included.

## Built with
Python, pandas, HTML

## Rebuild the dashboard
```bash
pip install pandas
python build_dashboard.py --input-dir path/to/csvs --out-dir dashboard_output
```
