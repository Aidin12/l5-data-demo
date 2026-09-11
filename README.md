# L5 Data Engineer - Hackathon Data for Module 3

Public repository of raw data files used in the **BPP Level 5 Data Engineer Apprenticeship**, Module 3 (Programming and Scripting Essentials), Hackathon 1.

Maintained by **Nidia** — Data Engineering Lecturer, BPP School of Technology.
All rights reserved: BPP University 

---

## What's in this repo

| File | Rows / Lines | Size | Description |
|------|-------------:|-----:|-------------|
| `orders.csv` | ~50,750 | ~4 MB | Denormalised order lines from the fictional "Comet Retail" business. Contains intentional duplicates and null values for learners to clean. |
| `access.log` | ~100,000 | ~8.7 MB | Apache-style web server access log. Contains ~1% malformed lines for learners to skip-and-tally. |

**These files are the raw input for the Hackathon 1 pipeline.**
They are synthetic, generated for teaching purposes, and contain no real personal or business data.

---

## For learners — how to load the data

In your Colab notebook, paste this into a cell **before** Station 1:

```python
import urllib.request
from pathlib import Path

RAW = Path('data/raw')
RAW.mkdir(parents=True, exist_ok=True)

BASE = 'https://raw.githubusercontent.com/Aidin12/l5-data-demo/main/'
for name in ['orders.csv', 'access.log']:
    urllib.request.urlretrieve(BASE + name, RAW / name)
    print(f'✓ Downloaded {name}')
```

Run the cell — you should see two green ticks. Both files will appear in the `data/raw/` folder in your Colab sidebar. Then proceed with Station 1 in your Learner Instructions document.

---

## What the data represents

You are joining **Comet Retail**, a fictional e-commerce business, as their new data engineer on your first day.

- The **sales team** has sent you a messy CSV of orders (`orders.csv`) — one row per order line, denormalised, with the kind of data quality issues that show up in real business systems.
- The **DevOps team** has sent you a raw web server log (`access.log`) — Apache format, mostly clean but with the kind of malformed lines any production log will contain.

Your job across the hackathon: turn these two messy raw files into tidy, analysis-ready tables plus three data-driven insights, wrapped in a one-click pipeline. Details are in your Learner Instructions document.

---

## About the intentional data quality issues

The mess is deliberate. Real data engineering is not writing perfect code against perfect data — it's making sound decisions about imperfect data and documenting your reasoning.

Specifically, `orders.csv` contains:
- Duplicate rows (identical repeats caused by a hypothetical import error)
- Missing values in three columns (user name, product name, unit price)

`access.log` contains:
- Approximately 1% malformed lines (random characters where a proper log line should be)

Handling these correctly — with justification — is the core learning outcome of the hackathon.

---

## Licence

Materials in this repository are made available for educational use under the [MIT Licence](https://opensource.org/licenses/MIT).

All rights reserved - BPP University 
---


