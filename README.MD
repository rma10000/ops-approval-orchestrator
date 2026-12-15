## Ops-approval-orchestrator

[![Guardrail & KPI Tests](https://github.com/rma10000/ops-approval-orchestrator/actions/workflows/test.yaml/badge.svg)](https://github.com/rma10000/ops-approval-orchestrator/actions/workflows/test.yaml)

A local multi-agent operations tool that routes support tickets, blocks over-budget or overbought purchase orders, generates PDF purchase orders, and pauses for human approval before updating live SQLite inventory (£0 runtime cost)

### Why I Built This 

Giving an AI agent direct write access to procurement budgets and warehouse stock is a fast way to lose money. Standard agent workflows routinely hallucinate stock math, approve unvetted suppliers, or bypass company spend limits

This tool turns multi-agent operations into a controlled, step-by-step workflow:
* Hard Python guardrails over LLM autonomy: Separates LLM risk scoring (evaluate_order_risk) from deterministic Python checks (finalize_decision). Any purchase order scored under 5/10 (exceeding the £1,000 cap, using an unapproved vendor, or flagged OVERBOUGHT) is automatically blocked even if a human reviewer types y
* Zero-token BI arithmetic: Calculates sell-through percentages (Actual / Projected) and weeks of cover in pandas before the LLM sees the data, eliminating arithmetic errors and keeping token usage minimal
* Audit and compliance ready: In FCA-regulated FinTech and enterprise teams, automated financial approvals cannot happen without a paper trail. Every run logs state transitions to ops_audit.db, saves LangGraph checkpoints (checkpoints.db), generates timestamped PDF purchase orders (po_YYYYMMDD_HHMMSS.pdf), and exports a multi-tab Excel report (weekly_department_report.xlsx)


### Before and After (What it Solves)

#### Before #### 
- An agent receives an urgent restock request for 27-inch Monitors or an unapproved supplier order over £1,000, miscalculates sell-through rates in prompt text, and writes bad stock updates straight to the database

#### After ####
- Blocked Risk Run: A restock request for 27-inch Monitors (53.3% sell-through, flagged OVERBOUGHT) or an order over £1,000 triggers a low Supervisor risk score (< 5/10). Even if a reviewer approves it at the terminal prompt, deterministic Python guardrails override the decision, block the SQLite write, and log the rejection
- Approved Restock Run: A valid restock for USB-C Docks (116.7% sell-through, CRITICAL LOW) from an approved vendor under £1,000 generates po_YYYYMMDD_HHMMSS.pdf, pauses for sign-off, increments SQLite inventory upon approval, and flips the item to HEALTHY in weekly_department_report.xlsx

## System Design
![System Design](docs/opsapprovalsystemdesign.svg)

## First Time Setup and Launch
Offline pytest guardrails run with zero API key required. Add a free LLM_API_KEY from Groq to .env (LLM_BASE_URL=https://api.groq.com/openai/v1) to run the live simulator and evals

**Mac & Linux:**
```bash
git clone https://github.com/rma10000/ops-approval-orchestrator
cd ops-approval-orchestrator

python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env       # Add your Groq API key (LLM_API_KEY) and set LLM_BASE_URL=https://api.groq.com/openai/v1
python -m pytest test -v   # Run offline guardrail & stock math tests (£0 cost)
python -m evals            # Run 12-case routing & policy guardrail benchmark
python -m simulate         # Run 4-event live simulation with human approval prompts

```

**Windows (Powershell 5.1)**
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
git clone https://github.com/rma10000/ops-approval-orchestrator.git; cd ops-approval-orchestrator
python -m venv .venv; .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
python -m pytest test -v; python -m evals; python -m simulate
```

**Windows (Powershell 7+)**
```powershell
git clone https://github.com/rma10000/ops-approval-orchestrator.git && cd ops-approval-orchestrator
python -m venv .venv && .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
python -m pytest test -v && python -m evals && python -m simulate
```

### Rerunning Later 

You only need to install packages once. Next time, turn on your virtual environment and run the simulator

**Mac/Linux:**
```bash
source .venv/bin/activate && python -m simulate
```

**Windows (Powershell 5.1+)**
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass; .\.venv\Scripts\Activate.ps1; python -m simulate
```


**Windows (Powershell 7+)**
```powershell
.\.venv\Scripts\Activate.ps1 && python -m simulate
```

## How It Works

Incoming requests pass through a shared `OpsState` graph backed by SQLite checkpoints:

1. **Memory & BI Metrics (`sync_memory_and_metrics`):** Logs incoming events to `ops_audit.db`, checks live warehouse levels in SQLite, and generates a multi-tab Excel workbook (`weekly_department_report.xlsx`) covering Support KPIs, Stock Control, and Growth Targets
2. **Intent Router (`route_request`):** Classifies incoming tickets into `stock`, `planning`, or `support` and routes them down the matching branch.
3. **Procurement & PDF Generation (`draft_stock_order`):** Extracts supplier, item, quantity, and GBP total via `@tool` calling (`generate_purchase_order_pdf`), generates a timestamped PDF purchase order (`po_YYYYMMDD_HHMMSS.pdf`), and drafts the supplier email
4. **Supervisor Risk Rater (`evaluate_order_risk`):** Scores purchase orders (`1–10`) against company spend caps (`£1,000` max), approved vendors, and sell-through rates (`OVERBOUGHT` / `SLOW-MOVING` flags) using a strict Pydantic schema
5. **Human Approval Gate (`await_human_signoff`):** Pauses execution via LangGraph `interrupt()` and displays the Supervisor risk rating, timestamped PDF filename, and email draft before any stock mutations occur
6. **Multi-Horizon Forecast (`generate_forecast`):** Uses current sell-through rates and baseline revenue figures to generate best-case and worst-case projections for tomorrow, next week, next month, and next year

### Benchmarks & Test Results

Local verification and evaluation results from `openai/gpt-oss-120b` via Groq (`£0` runtime cost):

| Suite | Cases | Result | What It Tests |
| :--- | :---: | :---: | :--- |
| **Offline Unit Guardrails (`pytest`)** | 4 | 100% (4/4) | Policy score overrides, human rejection handling, and stock health classification |
| **Intent Routing (`evals`)** | 6 | 100% (6/6) | Routes `stock`, `planning`, and `support` tickets accurately |
| **Policy & Overbought Guardrails (`evals`)** | 6 | 100% (6/6) | Rejects `> £1,000` POs, unknown vendors, and `OVERBOUGHT` SKUs |

### Engineering Trade-offs

* Closed-loop SQLite state: Warehouse stock lives in a persistent SQLite `inventory` table rather than static prompt text, so when an approved PO passes both the Supervisor score threshold and human sign-off, `increment_stock()` updates the table and refreshes `weekly_department_report.xlsx` so `CRITICAL LOW` items flip to `HEALTHY` on subsequent runs
* Rate-limit resilience (`tenacity`): Wraps chained multi-agent LLM calls in exponential backoff (`429`) with randomised jitter (`2s–30s`) to prevent dropped state on free tier endpoints

### Project Structure

```diff
@@ ops-approval-orchestrator/ @@
  ├── .github/
  │   └── workflows/
+ │       └── test.yml               # Pytest CI for policy guardrails & stock math
@@ ├── src/ @@
  │   ├── __init__.py
+ │   ├── state.py                   # TypedDict graph state & Pydantic schemas
+ │   ├── db.py                      # SQLite audit log, inventory table & Excel exporter
+ │   ├── tools.py                   # @tool functions for PDF POs & audit log lookups
+ │   ├── agents.py                  # Router, Memory, Procurement, Risk Rater & Forecast nodes
+ │   └── graph.py                   # LangGraph state machine, edges & SqliteSaver checkpoints
@@ ├── test/ @@
  │   ├── __init__.py
+ │   └── test_guardrails.py         # Offline unit tests for policy overrides & stock status
+ ├── simulate.py                    # 4-event live operational simulator with terminal sign-off
+ ├── evals.py                       # 12-case routing & policy guardrail benchmark
  ├── .env.example
  ├── .gitignore
  ├── requirements.txt
  └── README.md
```
