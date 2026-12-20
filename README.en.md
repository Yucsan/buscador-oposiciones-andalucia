# 🔎 The search app: public-sector openings in Andalusia, position by position

<p align="center">
  <a href="https://yucsan.github.io/buscador-oposiciones-andalucia/"><img src="docs/boton-web-en.svg" width="440" alt="Open the live app"></a><br>
  <sub>Updates itself Monday to Saturday. Nothing to install.</sub>
</p>

[![CI](https://github.com/Yucsan/buscador-oposiciones-andalucia/actions/workflows/ci.yml/badge.svg)](https://github.com/Yucsan/buscador-oposiciones-andalucia/actions/workflows/ci.yml)
[![Update job openings](https://github.com/Yucsan/buscador-oposiciones-andalucia/actions/workflows/actualizar.yml/badge.svg)](https://github.com/Yucsan/buscador-oposiciones-andalucia/actions/workflows/actualizar.yml)

**[Leer este README en español](README.md)**

A free web app to search public-sector job openings from town councils and other local bodies in Andalusia,
**position by position**, with filters for province, municipality, job type, open access and open deadline.

🧪 The model and the method come from the experiment [comparativa-llm-oposiciones](https://github.com/Yucsan/comparativa-llm-oposiciones).

## Why we built this second part

**The problem:** openings are scattered across several official gazettes (BOE, BOP, BOJA), written as long
texts with no common format, and reading them by hand every day is not practical.

The [experiment](https://github.com/Yucsan/comparativa-llm-oposiciones) showed that a local AI model could read them, but it had to
be called one announcement at a time and returned a single label: nobody could use it to look for a job. This
project turns it into something useful: it downloads the announcements on its own, splits out **each
position** and shows them on a website. For now it covers the BOE; BOP and BOJA are left for later.

## Everything runs inside GitHub

No server, no GPU, no paid API and no computer left on at home:

| GitHub piece | What it does here |
|---|---|
| **GitHub Actions**, daily job (`actualizar.yml`) | Monday to Saturday it starts a machine, installs Ollama, classifies new announcements and commits the data |
| **GitHub Actions**, publishing (`desplegar.yml`) | Rebuilds the website whenever the data or the code change |
| **GitHub Actions**, checks (`ci.yml`) | Lint, tests and build on every push |
| **GitHub Pages** | Hosts the website for free |

## How it works

```
Every day, Monday to Saturday (GitHub Actions, free on public repos)
  1. BOE open-data API ─► new announcements from local government in Andalusia
  2. Rules (no AI)     ─► organisation, municipality, province, deadline and estimated closing date, link
  3. Local LLM         ─► list of positions: name, category, selection system, access, employment type
     Ollama + Qwen2.5 3B on the CPU of GitHub's machine, output constrained to JSON Schema
  4. Guardrails        ─► Pydantic: closed set of values, no made-up fields, each position name
                          must appear in the announcement; on failure, 1 retry; otherwise "unclassified"
  5. Rules             ─► number of openings ("Cuarenta y tres plazas de…", i.e. "43 positions of…")
  6. commit of data/web/*.json
          │
          ▼
Static React + TypeScript (Vite) site: filters in the browser, no server
```

**What the AI does and what the rules do.** Whatever the BOE always writes the same way (organisation,
deadline, number of openings) is extracted with rules: they do not fail, take no time and are covered by
tests. The AI is used only where the text has to be understood: splitting the positions and classifying
them. In early tests the AI almost always answered "1 opening"; the rules get the number right for all 114
positions in the validation set.

## What improves on the experiment

| Experiment | Search app |
|---|---|
| One label per announcement; if there were several positions, `varias` ("several") | **One row per position**: "Architect + Labourer" no longer hides the labourer position |
| API that classifies on demand (~10 s) | **Everything classified in advance** every day: the site filters instantly |
| No interface | **React web app** with filters, deadlines and a link to the official announcement |
| Evaluation only | **Automated daily pipeline** on GitHub Actions, with no server or GPU |

## Results

Evaluation on the 80 hand-labelled announcements (114 positions), Qwen2.5 3B (Q4_K_M) on CPU, prompt `p1`.
Every run is recorded in [`experimentos/experimentos.csv`](experimentos/experimentos.csv) with its commit.

| Metric | First version | With the "plaza de" repair |
|---|---|---|
| Perfect announcements (everything right) | 57.5% | **62.5%** |
| Announcement type | 93.8% | **97.5%** |
| Positions found (recall) | 94.7% | **97.4%** |
| Correct positions (precision) | 96.4% | **96.5%** |
| Position category | 67.5% | **71.1%** |
| Selection system (exam, merits…) | 83.3% | **86.0%** |
| Access (open, internal promotion…) | 80.7% | **83.3%** |
| Civil servant / contract staff | 94.7% | **97.4%** |
| "Can I apply": precision / recall | 100% / 86.5% | **100% / 90.4%** |
| Unclassified announcements (guardrail) | 5.0% | **1.3%** |
| Time per announcement (laptop, no GPU) | 13.5 s | **12.8 s** |

**How to read it.** What matters most to a job seeker is "can I apply": when the site says a position is
open access, it was right 100% of the time on this set (it did not send you to internal-promotion
positions); it misses 1 in 10. Category is the weakest point: the model confuses "technician" with
"administrative" when the announcement mentions the "General Administration scale".

**Lessons learned:**

- **Rules for what the BOE always writes the same way.** The LLM almost always answered "1 opening"; the
  rules get the number right for all 114 positions.
- **Repair in the guardrail without loosening it.** The 5% of unclassified announcements came from the AI
  copying "plaza de Policía Local" ("position of Local Police") instead of "Policía Local". Now that prefix
  is removed only if the name then does appear in the text: a made-up name is never accepted.
- **Be careful with examples in the prompt.** In the experiment, adding made-up examples made real results worse (the
  model over-generalised); that is why `p1` has no examples.
- **In production, one slow announcement must not bring down the run.** On the first load, a very long
  announcement exceeded the time limit on GitHub's CPU. Now it is stored as "unclassified", retried another
  day, and progress is saved every 10 announcements.

## Structure

| Folder | Contents |
|---|---|
| `backend/clasificador/` | schema and guardrails, prompts, Ollama client, BOE rules, per-announcement processing |
| `backend/scripts/actualizar.py` | daily pipeline (download, rules, AI, save) |
| `backend/scripts/evaluar.py` | per-position evaluation against the labelled set |
| `data/validacion_plazas.jsonl` | 80 hand-labelled BOE announcements, position by position (114 positions) |
| `data/web/` | data read by the web app (updated by the daily pipeline) |
| `experimentos/experimentos.csv` | one row per evaluation: date, commit, machine, model, prompt and metrics |
| `web/` | React + TypeScript + Vite; tests with Vitest and Testing Library |
| `.github/workflows/` | `ci.yml` (lint, tests and build on every push) and `actualizar.yml` (daily pipeline) |

## Running locally

```bash
# Backend (Python 3.12+ and Ollama)
ollama pull hf.co/Qwen/Qwen2.5-3B-Instruct-GGUF:Q4_K_M
python -m venv .venv && .venv/Scripts/pip install -r backend/requirements-dev.txt   # Linux/Mac: .venv/bin/pip
python backend/scripts/actualizar.py --dias 7          # download and classify the last week
pytest && ruff check .

# Web (Node 22)
cd web && npm install
npm run dev                                            # http://localhost:5173
npm test
```

## Limitations

- **BOE only**: it covers all calls for posts at local bodies (the application period starts with their
  publication in the BOE), but not **temporary job pools**, which are usually published only in each
  province's gazette (BOP), nor the regional government's exams (BOJA).
- The **closing date is an estimate**: it discounts weekends and national holidays, not regional or local
  ones.
- **80 validation announcements** (114 positions): enough to compare versions, not to give a very precise
  figure. Some categories have very few examples (IT: 2 positions; labouring and cleaning: 3).
- The AI can be wrong: the site says so and always links to the official announcement.

Data: Agencia Estatal Boletín Oficial del Estado ([open data](https://www.boe.es/datosabiertos/)).
Independent project, not affiliated with the BOE or the hiring administrations.
