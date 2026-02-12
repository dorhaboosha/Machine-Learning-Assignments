# Machine Learning Assignments (Python)

Solutions and implementations for a **“Machine Learning from Data”** university course.  
Each assignment folder includes:

- a **Jupyter notebook (`.ipynb`)** with the assignment instructions / experiments
- a **Python file (`.py`)** with the core implementations and helper methods  
  *(Assignment 5 is a PDF – theory write‑up.)*

---

## Repository structure

```
Machine Learning Assignments/
├─ assignment 1/
│  ├─ hw1.ipynb
│  └─ hw1.py
├─ assignment 2/
│  ├─ hw2.ipynb
│  └─ hw2.py
├─ assignment 3/
│  ├─ hw3.ipynb
│  └─ hw3.py
├─ assignment 4/
│  ├─ hw4.ipynb
│  └─ hw4.py
├─ assignment 5/
│  └─ Machine Learning- Assignment 5.pdf
└─ assignment 6/
   ├─ hw6.ipynb
   └─ hw6.py
```

---

## Assignments overview

| Assignment | Topic | What’s inside |
|---|---|---|
| 1 | **Linear Regression** | Notebook walkthrough + implementation code (`hw1.py`) |
| 2 | **Decision Trees** | Notebook experiments/analysis + tree-related utilities (`hw2.py`) |
| 3 | **MAP Classifier** | Notebook + MAP classifier implementation (`hw3.py`) |
| 4 | **Logistic Regression, Bayes & EM** | Notebook + implementations/plots (`hw4.py`) |
| 5 | **Kernel methods / SVM theory (written solutions)** | PDF write‑up (`Machine Learning- Assignment 5.pdf`) |
| 6 | **Clustering – k-means** | Notebook + k-means implementation (`hw6.py`) |

---

## Getting started

### 1) Clone the repository

```bash
git clone https://github.com/dorhaboosha/Machine-Learning.git
cd Machine-Learning
```

### 2) Create a virtual environment (recommended)

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3) Install dependencies

Install all dependencies using the included `requirements.txt`:

```bash
pip install -r requirements.txt
```

> If you get a permission error on Windows PowerShell, run:
> `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`

---

## How to run

### Run a notebook
From the repo root:
```bash
jupyter notebook
```
Then open the relevant `assignment X/hwX.ipynb`.

### Run a Python solution file
Example:
```bash
python "Machine Learning Assignments/assignment 1/hw1.py"
```

> Some assignments are designed to be executed primarily via the notebook.  
> If a `.py` file doesn’t produce output when run directly, open the notebook instead.
