# Databricks Hands-on Lab Template

A reusable, data-driven version of the [Wanderbricks Hands-on Lab](https://github.com/Jiyu-Kim/databricks-wanderbricks-hands-on-lab).
Every workshop built from it has **the same 7 steps and the same outputs**: a Lakeflow pipeline
(Bronze, Silver, Gold), an AI/BI dashboard, Unity Catalog Metric Views and a Domain, a Genie Agent
improved with Monitoring, Benchmark and Pages, documents in a Volume, and Genie One. What changes
per workshop is the **data**, the **architecture** it comes from, and the **story**.

```
workshops/<name>/workshop.yaml ──┐
templates/ (pages, SQL, nav)  ───┼─► scripts/render.py ─► docs/eng + lab-files/eng ─► Zensical ─► site/
docs/assets/ (CSS, generic UI) ──┘
```

A Claude skill, `.claude/skills/adapt-hands-on-lab`, adapts the template to new data and
architecture: it profiles the data, writes the spec, dry-runs it on a workspace to measure every
number, and builds the site.

## Repository layout

```
templates/                 # page, lab-file and nav templates (shared by every workshop; Jinja2)
workshops/
  wanderbricks/            # reference example: reproduces the original lab
    workshop.yaml          #   the spec: data, architecture, story, expected results
    images/                #   screenshots that show this workshop's data
    files/                 #   Step 4.5 PDFs
docs/assets/               # CSS, JS, logo, persona avatars, data-free UI screenshots
scripts/
  render.py                # spec + templates -> site sources (also writes SCREENSHOTS_TODO.md)
  validate.py              # checks a spec against the lab contract
  new_workshop.py          # starts workshops/<name>/ from the reference
  dryrun.py                # builds the pipeline + Metric Views on a workspace and measures every number
  make_documents.py        # Step 4.5 PDFs from markdown in the spec
  build.sh                 # validate + render + zensical build
.claude/skills/adapt-hands-on-lab/   # the Claude skill and its references
```

`docs/eng/`, `lab-files/` and `zensical.eng.toml` are generated and git-ignored. Edit
`templates/` or the spec, never the generated files.

## Quick start

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
ZENSICAL=.venv/bin/zensical PYTHON=.venv/bin/python scripts/build.sh          # builds the reference
.venv/bin/zensical serve -f zensical.eng.toml -a localhost:8000
```

## Build a workshop for new data

With Claude Code, open this repo and ask: *"Create a workshop for <fictional company> from
<tables or files> arriving via <architecture>."* The `adapt-hands-on-lab` skill runs the steps
below. By hand:

```bash
.venv/bin/python scripts/new_workshop.py acme-retail          # copy the reference spec
# edit workshops/acme-retail/workshop.yaml (see .claude/skills/adapt-hands-on-lab/references/)
.venv/bin/python scripts/validate.py --workshop workshops/acme-retail
.venv/bin/python scripts/dryrun.py --workshop workshops/acme-retail --profile <cli-profile> --warehouse-id <id>
#   -> copy measured numbers from workshops/acme-retail/measured.yaml into the spec
.venv/bin/pip install -r requirements-tools.txt && .venv/bin/python scripts/make_documents.py --workshop workshops/acme-retail
WORKSHOP=workshops/acme-retail ZENSICAL=.venv/bin/zensical PYTHON=.venv/bin/python scripts/build.sh
```

### What the data must look like

One **dimension** table, a **main fact** (with an amount, a status or type column, and dates) and
a **secondary fact** with many rows per main-fact row, plus some real data-quality issues. The full
contract, and why each piece is needed, is in
[`references/contract.md`](.claude/skills/adapt-hands-on-lab/references/contract.md).

### Architectures supported

| `architecture.mode` | Source | Bronze reads with |
|---|---|---|
| `uc_table` | Unity Catalog tables | `STREAM(catalog.schema.table)` |
| `files` | a Volume or S3 / ADLS / GCS path | Auto Loader `read_files()` |
| `federation` | Redshift, Snowflake, BigQuery, PostgreSQL... via Lakehouse Federation | batch Materialized Views |

`architecture.upstream` draws the customer's own systems on the home-page diagram. Details:
[`references/architecture-modes.md`](.claude/skills/adapt-hands-on-lab/references/architecture-modes.md).

### Screenshots

`docs/assets/images/` holds only screenshots with no example data in them (menus, dialogs).
Screenshots that show data live in each workshop's `images/` folder under the same path. A page
shows a screenshot only if the file exists, so a new workshop renders cleanly with text alone;
`workshops/<name>/SCREENSHOTS_TODO.md` lists what to capture.

## Publishing

Push to `main` and GitHub Actions publishes the workshop named in the one-line `.workshop`
file (default `workshops/wanderbricks`) to GitHub Pages.

The site also hosts one lab **track per branch**. A push to `main`, `genie_agent` or `agent_bricks`
rebuilds every branch and publishes them together:

| Branch | Path | Lab |
|---|---|---|
| `main` | `/` | Reference lab |
| `genie_agent` | `/genie_agent/` | Track 1: Create a Genie Agent and serve it as an MCP |
| `agent_bricks` | `/agent_bricks/` | Track 2: Move your agentic system onto Databricks and apply enterprise governance |

Each branch builds with its own `scripts/build.sh`. To add a track, add the branch to `on.push.branches`
and `TRACKS` in `.github/workflows/deploy-pages.yml`, on every branch. Locally, `WORKSHOP=workshops/<name>`
overrides it. **This repository is public**:
only commit anonymized data descriptions and fictional company names. For a customer-specific
workshop, use a private fork.

## Page index

Every page published on the GitHub Pages site, one list per branch. Each list follows that
branch's navigation order.

### Reference lab

Branch `main`, site [/eng/](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/).

- [Wanderbricks Hands-on Lab](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/)
- [Introduction](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/00-introduction/)
  - [Prerequisites](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/00-introduction/prerequisites/)
  - [Wanderbricks Scenario & Personas](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/00-introduction/scenario/)
- [1) Build a Lakeflow Pipeline](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/01-lakeflow-pipeline/)
  - [1.1) Bronze: Ingest Source Data](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/01-lakeflow-pipeline/1-1-bronze/)
  - [1.2) Silver & Gold: Cleanse and Customer 360](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/01-lakeflow-pipeline/1-2-silver-gold/)
  - [1.3) Run the Pipeline and Check Results](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/01-lakeflow-pipeline/1-3-run/)
  - [1.4) (Optional) Genie Code and Visual Data Prep](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/01-lakeflow-pipeline/1-4-optional-genie-code-vdp/)
- [2) Build an AI/BI Dashboard](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/02-aibi-dashboard/)
  - [2.1) Create the Dataset and Tabs](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/02-aibi-dashboard/2-1-dataset/)
  - [2.2) Build Core Widgets](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/02-aibi-dashboard/2-2-widgets/)
  - [2.3) Build with Genie Code](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/02-aibi-dashboard/2-3-genie-code/)
- [3) Build Unity Catalog Semantics](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/03-uc-semantics/)
  - [3.1) Metric View: Bookings](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/03-uc-semantics/3-1-mv-bookings/)
  - [3.2) Metric View: Reviews](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/03-uc-semantics/3-2-mv-reviews/)
  - [3.3) Create and Link a Domain](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/03-uc-semantics/3-3-domain/)
- [4) Build and Improve a Genie Agent](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/04-genie-agent/)
  - [4.1) Create a Genie Agent](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/04-genie-agent/4-1-create/)
  - [4.2) Monitoring: Collect Business Feedback](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/04-genie-agent/4-2-monitoring/)
  - [4.3) Benchmark: Evaluate Accuracy](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/04-genie-agent/4-3-benchmark/)
  - [4.4) Improve: Update Metric View and Create Pages](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/04-genie-agent/4-4-improve/)
  - [4.5) (Optional) Analyze Documents with Volumes](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/04-genie-agent/4-5-volumes/)
- [5) Ask with Genie One](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/05-genie-one/)
- [Wrap-up](https://alongjohnson.github.io/databricks-template-hands-on-lab/eng/99-wrap-up/)

### Track 1: Create a Genie Agent and serve it as an MCP

Branch `genie_agent`, site [/genie_agent/eng/](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/).

- [Track 1: Genie Agent as MCP](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/)
- [Introduction](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/00-introduction/)
  - [Prerequisites](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/00-introduction/prerequisites/)
  - [Wanderbricks Scenario & Personas](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/00-introduction/scenario/)
- [1) Build a Lakeflow Pipeline](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/01-lakeflow-pipeline/)
  - [1.1) Bronze: Ingest Source Data](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/01-lakeflow-pipeline/1-1-bronze/)
  - [1.2) Silver & Gold: Cleanse and Customer 360](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/01-lakeflow-pipeline/1-2-silver-gold/)
  - [1.3) Run the Pipeline and Check Results](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/01-lakeflow-pipeline/1-3-run/)
  - [1.4) (Optional) Genie Code and Visual Data Prep](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/01-lakeflow-pipeline/1-4-optional-genie-code-vdp/)
- [2) Build Unity Catalog Semantics](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/03-uc-semantics/)
  - [2.1) Metric View: Bookings](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/03-uc-semantics/3-1-mv-bookings/)
  - [2.2) Metric View: Reviews](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/03-uc-semantics/3-2-mv-reviews/)
  - [2.3) Create and Link a Domain](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/03-uc-semantics/3-3-domain/)
- [3) Build and Improve a Genie Agent](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/04-genie-agent/)
  - [3.1) Create a Genie Agent](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/04-genie-agent/4-1-create/)
  - [3.2) Monitoring: Collect Business Feedback](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/04-genie-agent/4-2-monitoring/)
  - [3.3) Benchmark: Evaluate Accuracy](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/04-genie-agent/4-3-benchmark/)
  - [3.4) Improve: Update Metric View and Create Pages](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/04-genie-agent/4-4-improve/)
  - [3.5) (Optional) Analyze Documents with Volumes](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/04-genie-agent/4-5-volumes/)
- [4) Serve Your Genie Agent as an MCP](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/06-mcp/)
  - [4.1) Get Access and the Server URLs](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/06-mcp/6-1-access/)
  - [4.2) Connect a Coding Agent](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/06-mcp/6-2-coding-agent/)
  - [4.3) Call Genie from Your Product Agent](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/06-mcp/6-3-product-agent/)
  - [4.4) Govern and Observe in Unity Gateway](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/06-mcp/6-4-govern/)
- [5) Bring Your Own Data](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/07-byod/)
- [Wrap-up](https://alongjohnson.github.io/databricks-template-hands-on-lab/genie_agent/eng/99-wrap-up/)

### Track 2: Move your agentic system onto Databricks and apply enterprise governance

Branch `agent_bricks`, site [/agent_bricks/eng/](https://alongjohnson.github.io/databricks-template-hands-on-lab/agent_bricks/eng/).

- [Home](https://alongjohnson.github.io/databricks-template-hands-on-lab/agent_bricks/eng/)
- [Introduction](https://alongjohnson.github.io/databricks-template-hands-on-lab/agent_bricks/eng/00-introduction/)
  - [Scenario: Wanda](https://alongjohnson.github.io/databricks-template-hands-on-lab/agent_bricks/eng/00-introduction/scenario/)
  - [Prerequisites](https://alongjohnson.github.io/databricks-template-hands-on-lab/agent_bricks/eng/00-introduction/prerequisites/)
- [1) Run the Agent You Have Today](https://alongjohnson.github.io/databricks-template-hands-on-lab/agent_bricks/eng/01-external-agent/)
- [2) Govern Model Calls with Unity Gateway](https://alongjohnson.github.io/databricks-template-hands-on-lab/agent_bricks/eng/02-unity-gateway/)
- [3) Trace with MLflow into Unity Catalog](https://alongjohnson.github.io/databricks-template-hands-on-lab/agent_bricks/eng/03-tracing/)
- [4) Move the Agent onto Agent Runtime](https://alongjohnson.github.io/databricks-template-hands-on-lab/agent_bricks/eng/04-agent-runtime/)
  - [4.1) Governed Tools as UC Functions](https://alongjohnson.github.io/databricks-template-hands-on-lab/agent_bricks/eng/04-agent-runtime/4-1-uc-functions/)
  - [4.2) Port the Agent with Agent Bricks](https://alongjohnson.github.io/databricks-template-hands-on-lab/agent_bricks/eng/04-agent-runtime/4-2-port/)
  - [4.3) Run Locally and Approve Actions](https://alongjohnson.github.io/databricks-template-hands-on-lab/agent_bricks/eng/04-agent-runtime/4-3-run-local/)
  - [4.4) Deploy and Trace](https://alongjohnson.github.io/databricks-template-hands-on-lab/agent_bricks/eng/04-agent-runtime/4-4-deploy/)
- [5) Evaluate and Gate Releases](https://alongjohnson.github.io/databricks-template-hands-on-lab/agent_bricks/eng/05-evaluate/)
- [6) Human Review and Monitoring](https://alongjohnson.github.io/databricks-template-hands-on-lab/agent_bricks/eng/06-review-monitor/)
- [7) (Optional) Train and Serve a Model](https://alongjohnson.github.io/databricks-template-hands-on-lab/agent_bricks/eng/07-train-serve/)
- [Wrap-up: Your Governance Evidence](https://alongjohnson.github.io/databricks-template-hands-on-lab/agent_bricks/eng/99-wrap-up/)

### Day 2 hands-on build: AI-assisted setup and first data

Branch `day2_build`, site [/day2_build/eng/](https://alongjohnson.github.io/databricks-template-hands-on-lab/day2_build/eng/). Prompt-driven setup day that ends by routing to Track 1 or Track 2. Links go live once the `day2_build` branch is added to the Pages workflow.

- [Home](https://alongjohnson.github.io/databricks-template-hands-on-lab/day2_build/eng/)
- [1) Prerequisites](https://alongjohnson.github.io/databricks-template-hands-on-lab/day2_build/eng/01-prerequisites/)
- [2) Set Up Your Dev Environment](https://alongjohnson.github.io/databricks-template-hands-on-lab/day2_build/eng/02-dev-environment/)
- [3) Install Databricks Skills](https://alongjohnson.github.io/databricks-template-hands-on-lab/day2_build/eng/03-skills/)
- [4) Ingest Your First Data](https://alongjohnson.github.io/databricks-template-hands-on-lab/day2_build/eng/04-ingest/)
- [5) Choose Your Track](https://alongjohnson.github.io/databricks-template-hands-on-lab/day2_build/eng/05-choose-track/)

## Credits

Content, structure and screenshots of the reference workshop: [Jiyu Kim's Wanderbricks Hands-on Lab](https://github.com/Jiyu-Kim/databricks-wanderbricks-hands-on-lab).
The Korean edition lives in the upstream repository; this template is English-only (add a
language by adding a translated `templates/` set and a second nav config).
