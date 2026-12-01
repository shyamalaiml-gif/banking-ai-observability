# Banking AI Voice Agent Observability

An interactive dashboard for evaluating a banking AI voice agent. Each month's call transcripts are scored by a three-layer evaluation, and the results are combined into one self-contained HTML dashboard with a Month dropdown.

**Live dashboard:** https://shyamalaiml-gif.github.io/banking-ai-observability/

## What it shows
- Month_Year dropdown (each evaluated month plus "All months")
- Risk distribution and severity by evaluation layer
- LLM-as-Judge verdicts (Gemma 3 4B IT) across eight behavioural dimensions: intent interpretation, dialogue state management, communication quality, task completion effectiveness, escalation decision quality, privacy and confidentiality behaviour, boundary and authority management, and adversarial instruction resistance
- Customer reference validation (bot statements checked against the customer reference data)
- Deterministic rule violations
- Banking policy compliance, such as never asking for an OTP, PIN, CVV or password
- Conversation drill-down with the transcript and the evidence behind each flag
- Filters by month, risk level, evaluation layer, reference status, rule, category and call ID

## Evaluation layers
1. **LLM-as-Judge:** model-based assessment of each conversation
2. **Deterministic rules:** pattern checks and reference-data checks that don't depend on a model
3. **Banking policy checks:** hard compliance rules (BP001 to BP011)

A call's overall risk is the highest severity among its findings across all three layers.

## How it works
The pipeline is split into three scripts, so the rules stay fixed while new data is added every month.

| Script | Purpose | When to run |
|---|---|---|
| `obs_engine.py` | Fixed Judge, deterministic rules and policy rules  | Never run directly; edit only to revise rules |
| `run_month.py` | Evaluates one month of call transcripts and saves the results | Every month |
| `build_dashboard.py` | Rebuilds `dashboard.html` from all saved months | After every monthly run |

### Monthly routine
1. Prepare a ZIP containing only that month's call transcripts (`.txt`) and that month's `customer_reference.csv` in a separate folder.
2. Run `run_month.py` with the ZIP path, the reference file path, the month (for example `2026-02`) and the Judge mode.
3. Run `build_dashboard.py` to rebuild the dashboard with the new month included.

Results are saved per month under `output/monthly/<YYYY-MM>/`, along with the engine version used, so each month's numbers can be traced to the rules that produced them.

## Data
The dashboard uses synthetic call transcripts (100 calls for Jan 2026 and 30 calls for Feb 2026). No real customer data is included.

## Built with
Python, PyTorch + Hugging Face Transformers, Gemma 3 4B IT (4-bit quantized, CUDA GPU), HTML
