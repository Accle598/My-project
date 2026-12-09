# AI Production Planning Agent

An explainable production-planning demonstration system for small and medium-sized manufacturing workshops. The application combines orders, materials, machines, and workers into a single production snapshot and generates scheduling proposals. A proposal can become `ACTIVE` only after human approval. Machine downtime, material shortages, and urgent orders can be evaluated in an isolated sandbox before a revised plan is proposed.

**New to the project?** Start with the [Feature Map](#feature-map), then follow [DEMO.md](DEMO.md) for a walkthrough. The detailed requirements, architecture, and implementation tasks are documented in [requirements.md](.kiro/specs/production-planning-agent/requirements.md), [design.md](.kiro/specs/production-planning-agent/design.md), and [tasks.md](.kiro/specs/production-planning-agent/tasks.md).

## Quick Start

Requires Python 3.11+ and Node.js 18+.

**Windows:** Double-click `start.cmd` in the project root, or run the following in PowerShell:

```powershell
.\start.ps1
```

On first launch, the script creates a virtual environment, installs dependencies, and migrates the database. **It does not automatically load demo data.** Once the backend and frontend are ready, it opens <http://localhost:5173>. Backend API documentation is available at <http://127.0.0.1:8000/api/docs>. The backend and frontend run in separate windows; close the corresponding window to stop each service. If port `8000` or `5173` is already in use, the launcher reports an error. Stop the existing service before restarting.

**macOS, Linux, or WSL:** From the project root, run:

```bash
cp .env.example .env   # First-time setup: configure SESSION_SHARED_PASSWORD and SESSION_SECRET_KEY
make dev
```

Configuration is managed through the root `.env` file. The browser prompts for `SESSION_SHARED_PASSWORD` on the first write operation. Core scheduling, approval, and structured What-if workflows do not require an LLM. To demonstrate live model capabilities, set `LLM_MODE=LIVE`; this calls the configured external gateway and may incur usage charges. `STUB` and `REPLAY` are intended only for offline testing or playback, and the interface identifies these as non-LIVE modes. A failed LIVE request is not silently replaced with simulated success text.

The Schedule button runs deterministic computation and does not call an external model. If a `PENDING_APPROVAL` plan already exists for the same day, the interface displays it and directs the user to Approval instead of creating a duplicate. The current LLM integration uses the HTTP gateway specified by `BEDROCK_GATEWAY_URL`. `LLM_AUTH_STYLE` supports Bearer authentication or the `X-API-Key` style used by the sample hackathon gateway. To enable LIVE mode, configure `LLM_MODE=LIVE`, the correct gateway URL, API key, model ID, `LLM_API_STYLE`, and `LLM_AUTH_STYLE`, then restart the backend. Configuration alone does not establish that the gateway is reachable; verify connectivity separately.

In local real-data mode (`APP_ENV=LOCAL`), scheduling, approval, What-if, quoting, risks, and insights use the computer's current time. Only explicit `APP_ENV=DEMO` or test mode fixes “today” at **2026-03-02 08:00**. The newer uploadable demonstration workbook uses dates beginning on 2026-09-26. See [DEMO.md](DEMO.md) for the full walkthrough.

## Feature Map

| Page / Route | Purpose | What to inspect during a demo |
| --- | --- | --- |
| Dashboard `/` | Summarises orders, materials, machines, workers, and plans | The `CNC-01` bottleneck, `MAT-STEEL-01` shortage, and `untrusted` labels on order notes |
| Schedule `/schedule` | Generates deterministic scheduling proposals | Gantt chart, reasons why jobs cannot be scheduled, suggested remedies, and comparison with the first-come-first-served (FCFS) baseline |
| Approval `/approval` | Approves, rejects, or revises proposals | Objective breakdown, input version, human approval gate; stale proposals are rejected |
| What-if `/whatif` | Read-only simulation of five structured scenario types, with optional natural-language translation | Differences from the current `ACTIVE` plan; formal proposals still require approval |
| Import & Mapping `/import` | Uploads CSV/XLSX files, previews column mappings, confirms imports, and rolls back batches | Source-to-target field mappings, normalised previews, and batch provenance |
| Risks `/risks` | Displays and refreshes the risk radar | Severity, affected entities, and whether narratives come from templates or the model |
| Preferences `/preferences` | Creates, activates, and reviews manually defined soft preferences; optionally extracts model-generated candidates | Preferences carry penalties but cannot override hard constraints; candidates require manual activation |
| Quote `/quote` | Simulates feasible delivery commitments for new enquiries | Earliest feasible completion time and impact on existing orders, without modifying the official plan |
| Insights `/insights` | Shows machine bottlenecks, capacity, and skill gaps | `CNC-01` utilisation and lack of substitute capacity; requires an `ACTIVE` plan |
| Value Ledger `/value` | Tracks KPIs, saved manual steps, execution levels, and cost assumptions | Current versus baseline values, measured versus projected figures, and CSV export |
| Trace Viewer `/traces` | Shows execution steps, tool calls, modes, and audit links | Why a decision was made, whether a model was used, and whether failures or fallbacks were recorded |

A plan comparison view is also available at `/plans/{a}/compare/{b}`. The current frontend has no direct navigation button for this route; enter two valid plan IDs in the URL. **Disruption registration and rescheduling, plan explanations, plan exports, and demo resets are available through APIs but do not yet have complete frontend workflows.** Demonstrate these through the API documentation or scripts rather than describing them as existing UI buttons.

### Shortest End-to-End Workflow

1. Review current resources and orders on the Dashboard.
2. Generate a `PENDING_APPROVAL` proposal in Schedule; inspect the Gantt chart, baseline comparison, and unschedulable-job explanations.
3. Approve the proposal to make it `ACTIVE`. The system permits `PARTIAL` plans but displays unscheduled jobs and reasons. Hard constraints and input versions are checked again before activation.
4. Simulate machine downtime or material shortages in What-if. Review the impact without changing production data; create and approve a new proposal only when necessary.
5. Use Risks, Insights, Value Ledger, and Traces to investigate risks, bottlenecks, business value, and decision history.

## Demo Dataset and CSV Samples

The complete demonstration workbook is [`planning-demo-2026-09-26.xlsx`](outputs/01a0d936-fc4b-73e1-8ca9-459e1052b6eb/planning-demo-2026-09-26.xlsx). It contains **11 worksheets and 89 data rows**, covering 6 products, 14 orders, 10 materials, 5 machines, and 8 workers, together with operations, bills of materials, deliveries, downtime, absences, and changeover rules. In an empty database, select the workbook in Import, verify the preview, and click **Confirm complete workbook import**. Then generate a plan in Schedule and approve it in Approval. Normal startup does not insert this dataset; scheduling reads imported business records rather than injecting resources based on demo IDs. See [IMPORT_WORKBOOK.md](IMPORT_WORKBOOK.md) for field definitions and the import sequence.

The legacy fixed seed remains available for tests and explicit resets but is not required for local real-data operation. To replace the demonstration workbook with real business data, preserve the column headers and linked IDs across the 11 sheets; no scheduling-code changes are needed.

Uploadable samples are located in [`backend/app/seed/samples/`](backend/app/seed/samples/README.md):

| Sample | Demonstrates | Usage |
| --- | --- | --- |
| `demo_material_shortage.csv` | Reduced steel and welding-wire stock | Import and inspect Dashboard, Risks, and a new plan; preferably reset independently before the demo |
| `demo_material_restock.csv` | Steel restocking to 520 kg | Compare unschedulable jobs before and after import; batch rollback can also be demonstrated |
| `demo_material_chinese_columns.csv` | Chinese column headers and an extra ERP notes column | Compare the source CSV and mapping table; show that notes are not imported as target fields, then inspect provenance and rollback |
| `demo_new_workers.csv` | Legacy worker-import example | Full shift and skill import is not currently supported; do not use this for real scheduling |
| `dirty_orders.csv` | Mixed date formats, blank headers, and unparseable quantities | Demonstrate mapping and validation issues only; do not confirm the import |
| `malicious_orders.csv` | Untrusted cell contents and injection defences | Use for adversarial evaluation and to demonstrate the security approach |

**Import limitations:** The new complete-workbook workflow imports all baseline scheduling configuration and orders in one operation, validating types, relationships, and operation sequences sheet by sheet. The existing daily-update workflow still supports LLM-assisted column mapping only for `ORDER` and `MATERIAL`. Both workflows preview data without writing to the database and create an import batch only after confirmation. Complete-workbook import requires an empty workspace; existing batches or mixed data are not silently overwritten. Incremental order imports verify that the referenced products already exist. Invalid cells must be corrected in the source file and uploaded again. Material imports preserve explicitly specified units and never treat `kg` as `pcs`.

## Design Principles and Demonstrable Innovations

1. **Reproducible decisions.** A deterministic Python core computes schedules, hard constraints, scores, FCFS baselines, sandbox scenarios, and autonomy levels. Identical snapshots and parameters yield identical results. Business metrics and official plans are not determined by unconstrained LLM text.
2. **Separation of recommendations and execution.** The model can assist with column mapping, natural-language What-if translation, explanations, risk narratives, and restricted rescheduling orchestration. Outputs undergo structured validation. Scenarios are simulated before proposals are created; only the approval workflow can activate an official plan.
3. **Explainable infeasibility.** Partially feasible plans identify blockers and suggested remedies for each affected job. Proposals and the FCFS baseline are compared using consistent metrics; What-if reports changes in lateness and deferrals.
4. **Visible security boundaries.** Uploaded content and order notes are treated as untrusted input. Tool calls are restricted by allowlists and budgets. Traces and audit records preserve the decision path. Deterministic core workflows remain available in fallback modes.
5. **Verifiable value.** Value Ledger separates cumulative measured values from projected costs, records manual steps and decision levels, and uses comparable baselines rather than unsupported claims of AI-driven optimisation.

The four-layer implementation consists of **React/Vite frontend → FastAPI with session authentication → orchestration and agent/tool gateway → deterministic Python scheduling core with SQLite persistence**. See [design.md](.kiro/specs/production-planning-agent/design.md) for detailed APIs, state machines, data structures, and constraints.

## Testing and Deployment

On POSIX systems or WSL, `make test` runs basic backend tests and frontend Vitest tests; `make eval` runs the fixed evaluation suite in REPLAY mode; and `make lint` runs Ruff, mypy, and frontend type checks. On Windows PowerShell, run `.venv\Scripts\python -m pytest tests --ignore=tests/eval` from `backend` and `npm.cmd run test` from `frontend`. See [SETUP.md](SETUP.md) and the [evaluation test guide](backend/tests/eval/README.md) for evaluation details and real-call cost boundaries.

The deployment target is a single AWS Lightsail instance with Caddy, a single-worker Uvicorn server, and SQLite WAL. See [deploy/README.md](deploy/README.md) for scripts and prerequisites. The development launcher in this repository is intended for local demonstrations, **not production deployment**.
