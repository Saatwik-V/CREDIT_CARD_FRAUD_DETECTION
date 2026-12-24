<picture>
  <source media="(max-width: 640px)" srcset="docs/assets/banner-phone.svg">
  <img src="docs/assets/banner.svg" width="100%" alt="Fraud Detection: linear algebra that flags card fraud with rank, QR and eigenanalysis on 10,000 transactions">
</picture>

<p align="center">
<br>
<b>Team project</b> &nbsp;·&nbsp; Linear Algebra and Analysis course, PES University &nbsp;·&nbsp; <a href="#try-it">Try it</a> &nbsp;·&nbsp; <a href="PROJECT_ANALYSIS_REPORT.md">Full analysis</a>
</p>

## What it does

Each of 10,000 card transactions becomes a row of 12 numbers. The project then uses linear algebra, not a black-box model, to decide which ones look fraudulent: it checks the features are independent, solves a least-squares problem with a QR decomposition, and uses eigenanalysis to see how fraud differs from normal spending.

<table>
  <tr>
    <td width="33%" valign="top"><h3>Checks the features</h3>A rank analysis shows all 12 features are independent, so none can be dropped as redundant.</td>
    <td width="33%" valign="top"><h3>Solves it stably</h3>Gram-Schmidt builds a QR decomposition, which solves the least-squares fit without the numerical trouble of the normal equations.</td>
    <td width="33%" valign="top"><h3>Explains the pattern</h3>Eigenanalysis of the covariance matrix shows where fraud sits relative to legitimate transactions.</td>
  </tr>
</table>

## How it works

<picture>
  <source media="(max-width: 640px)" srcset="docs/assets/flow-phone.svg">
  <img src="docs/assets/flow.svg" width="100%" alt="Build the matrix, check the rank, QR decomposition, eigenanalysis, then predict in a Flask page">
</picture>

The work is split across four notebooks in [`notebooks/`](notebooks/), one per stage, and a small Flask page in [`frontend/`](frontend/) scores a transaction you type in.

## Results

Measured on the saved predictions in `data/`, which I re-counted from the files:

| Measure | Value |
|---|---|
| Transactions | 10,000, of which 151 are fraud (1.51%) |
| Accuracy | 98.73% |
| Frauds caught | 81 of 151 (53.6%) |
| False alarms | 57 of 9,849 legitimate (0.58%) |
| Precision | 58.7% |

Accuracy looks high mostly because fraud is rare: a model that says "legitimate" every time would score 98.49%. The honest number is recall, and this model misses almost half of the fraud. It is a linear-algebra teaching project, not a production detector. [`PROJECT_ANALYSIS_REPORT.md`](PROJECT_ANALYSIS_REPORT.md) has the full walkthrough of each stage.

## Try it

```bash
pip install -r requirements.txt
python quickstart.py        # runs the whole pipeline
./run_frontend.sh           # starts the Flask page
```

<details>
<summary><code>ls</code>&nbsp; what is in the repository</summary>
<br>

| Path | What it is |
|---|---|
| `notebooks/` | The four stage notebooks: data and matrix, rank, QR and prediction, eigenanalysis |
| `frontend/` | Flask app and page that score a transaction |
| `data/` | Dataset and the saved matrices and predictions |
| `models/` | The saved model |
| `report/` | Quick start, structure and implementation notes, plus a results figure |

</details>
