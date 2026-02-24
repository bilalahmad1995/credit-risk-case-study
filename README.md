cat > README.md <<'EOF'

# Credit Risk Case Study

## Overview

This project performs:

- Data exploration & cleaning
- Risk profiling (custom segmentation using a Risk Index KPI)
- Baseline + enhanced logistic regression default prediction
- Summary recommendations and a 1-page PDF report

## Repo Structure

- `notebooks/` : analysis notebooks
- `reports/` : generated PDF summaries
- `src/` : helper code (optional)
- `data/` : ignored (raw datasets not committed)

## Setup

```bash
python -m venv .venv
source .venv/bin/activate  # Mac/Linux
# .venv\Scripts\activate   # Windows
pip install -r requirements.txt
```
