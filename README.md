
# Electric Appliances E‑Commerce Platform

This project implements an AI‑assisted multi‑agent workflow to design, specify, build, test, and document
an e‑commerce platform for electric appliances. Four orchestrated methodologies are demonstrated using
AutoGen and LangChain:

- AutoGen (Predefined Sequence)
- AutoGen (Round Robin)
- LangChain (Nested Sequential)
- LangChain (Round Robin)

Each notebook produces artifacts representing requirement gathering, system design, implementation,
testing, and documentation phases.

---

## Repository Contents

```
Experiment1_AutoGen_PredefinedSearch.ipynb
Experiment2_AutoGen_RoundRobin.ipynb
Experiment3_LangChain_NestedSequential.ipynb
Experiment4_LangChain_RoundRobin.ipynb
requirements.txt
.env   
```

---

##  Methodologies Compared

Each notebook executes the same problem but uses different agent orchestration patterns:

| Approach | Behavior Summary |
|---------|------------------|
| AutoGen Predefined Sequence | Rigid, deterministic role handoff |
| AutoGen Round Robin | Iterative agent collaboration |
| LangChain Nested Sequential | Layered evaluation/validation loops |
| LangChain Round Robin | Role rotation via LangChain primitives |

---

##  Requirements Gathering Summary

All workflows produce ~23 functional requirements such as:

- Product browsing, filtering, search
- Shopping cart, secure payments
- Order tracking, reviews/ratings
- Wishlist, product comparison
- Admin product management
- Email notifications

---

##  Design Summary

Artifacts include:

- Microservice‑style architecture
- MongoDB database ERD
- REST API endpoints
- Wireframes & UX flows
- Security & deployment plan

---

## Implementation Summary

The Software Engineer agent produces a development breakdown including:

- Frontend UI
- Backend API
- Admin panel

Total estimated ~1580 SLOC.

---

## Testing Summary

14 test cases validate:

- Browsing, filtering, searching
- Reviews, wishlist, comparison
- Order tracking
- Payment & admin tasks

Estimated ~5 days of effort.

---

## Documentation Summary

User & admin manuals + training materials (~15 pages).

---

# How to Run the Project

This repo contains four runnable notebooks, each demonstrating a different orchestration style for the
Electric Appliances E‑Commerce Platform:

-Experiment1_AutoGen_PredefinedSearch.ipynb
-Experiment2_AutoGen_RoundRobin.ipynb
-Experiment3_LangChain_NestedSequential.ipynb
-Experiment4_LangChain_RoundRobin.ipynb

They share one environment and configuration.

---

## 1️⃣ Prerequisites

- Python **3.11**
- Jupyter Notebook or JupyterLab
- Internet access
- An **OpenAI API key** stored in `.env`

Install dependencies from:

```
requirements.txt
```

---

## 2️⃣ Set Up a Virtual Environment

```bash
# macOS / Linux
python3.11 -m venv .venv
source .venv/bin/activate

# Windows (PowerShell)
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
```

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

---

## 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 4️⃣ Create `.env`

Your project root **must** contain:

```ini
OPENAI_API_KEY=YOUR_KEY_HERE
MODEL_NAME=gpt-4
TEMPERATURE=0.7
MAX_TOKENS=2000
PROJECT_NAME=Electric Appliances E‑Commerce Platform
PHASE=Phase_1_Waterfall
METHODOLOGY=Waterfall
MAX_TURNS=2
MAX_ROUNDS=15
LOG_LEVEL=INFO
SAVE_OUTPUTS=true
OUTPUT_DIR=outputs
```

➡️ Do **NOT** commit `.env`.

---

## 5️⃣ Launch Jupyter

```bash
jupyter notebook
# OR
jupyter lab
```

(Optional) If kernel doesn't appear:

```bash
python -m ipykernel install --user --name elecap --display-name "Python 3.11 (elecap)"
```

---

## 6️⃣ Run Any Notebook

Open one of the following:

- `Experiment1_AutoGen_PredefinedSearch.ipynb`
- `Experiment2_AutoGen_RoundRobin.ipynb`
- `Experiment3_LangChain_NestedSequential.ipynb`
- `Experiment4_LangChain_RoundRobin.ipynb`

Then click:

```
Run → Run All Cells
```

Outputs (design docs, logs, artifacts) will appear in `outputs/` **if**:

```
SAVE_OUTPUTS=true
```

---

## 7️⃣ (Optional) Run Headlessly

Install Papermill:

```bash
pip install papermill
```

Execute:

```bash
papermill ElectricAppliances_AutoGen_PredefinedSearch.ipynb outputs/predefined_executed.ipynb
```

Repeat for the others.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| ModuleNotFoundError | Activate venv + reinstall requirements |
| 401 Unauthorized | Your API key is missing or invalid |
| Output folder missing | Create `/outputs` manually |
| Kernel not listed | Re‑install ipykernel |

---
