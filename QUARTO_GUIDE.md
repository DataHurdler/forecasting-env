# Working with `.qmd` Files

Every assignment in this course is a **Quarto** document — a `.qmd` file. This page gets you set
up and shows you what you actually need to do with one.

You will never create a `.qmd` from scratch. You copy the assignment and fill in the blanks.

---

# Part 1 — Setting up

You need three things. Budget twenty minutes the first time.

## 1. Python

You need Python 3.12, 3.13, or 3.14. PyMC, which we use in the Bayesian weeks, will not install on
anything older. Python 3.15 is too new: pyGAM, which we use in Week 3, does not support it yet.
Check what you have:

```bash
python --version
```

If that fails, try `python3 --version`. If neither works, or yours is a version that does not fit,
install Python 3.14 from <https://www.python.org/downloads/>. The large button at the top of that
page offers 3.15, so scroll down to the list and choose 3.14. On Windows, **tick "Add Python to
PATH"** on the first screen of the installer. Missing that is the single most common Windows setup
problem.

Then make an environment and install everything in one command:

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

The `requirements.txt` in this repository lists every package the course needs. Using a virtual
environment (`.venv`) is worth the extra line: it keeps this course's packages separate from
anything else on your machine, and it makes "which Python am I actually running?" answerable.

**Then point your editor at it.** In VS Code: **⌘⇧P** (Windows: **Ctrl+Shift+P**) →
`Python: Select Interpreter` → choose the `.venv` you just made. Skipping this is the most common
first-week error in this course — you install the packages into one Python and the editor runs a
different one, and you get `requires the ipykernel package` or `ModuleNotFoundError` on code that
is perfectly correct.

`jupyter` is not optional. Quarto runs your Python through a Jupyter kernel, so rendering fails
without it — even though none of your code imports it.

**macOS, before Week 5:** `brew install libomp`, once. Without it `import xgboost` fails.

**A Mac with an Intel chip** (Apple menu → About This Mac) cannot run current PyTorch, which we use
in Weeks 7 to 10. Everything else installs normally. Write to me before Week 7 and we will find you
another way to run it.

## 2. Quarto

Download from <https://quarto.org/docs/get-started/> and run the installer. Then confirm:

```bash
quarto --version
```

Any 1.4 or newer is fine.

## 3. An editor — pick one

**Either of these works well. Choose one and stick with it.**

### Option A — VS Code

The most widely used editor in the industry, and the one you are most likely to meet again after
this course.

1. Install from <https://code.visualstudio.com/>
2. Click the Extensions icon in the left sidebar — four squares, one detached — or press
   `Ctrl+Shift+X` (`Cmd+Shift+X` on Mac)
3. Search for and install **two** extensions:

| Extension | Publisher | Why |
|---|---|---|
| **Quarto** | Posit | `.qmd` editing, the Render button, preview |
| **Python** | Microsoft | runs your code, picks the interpreter |

Both are free.

### Option B — Positron

Posit's editor, purpose-built for data science. **Quarto support is built in** — no extensions to
install — and it shows your variables and plots in dedicated panes, which many people find easier
when working with data.

1. Install from <https://positron.posit.co/>
2. That is the whole setup

If you have used RStudio, Positron will feel familiar immediately.

### Which should you choose?

Neither is wrong, and every instruction in this course works in both.

- **VS Code** if you want the more transferable skill, or you already use it for something else.
  More people use it, so more of the answers you find online will match what you see.
- **Positron** if you want less setup and a layout designed around data work. Fewer steps to get
  running, and the variable and plot panes are genuinely nice.

## Open the repository as a *folder*

Whichever you chose: **File → Open Folder** → select the repository folder. Not a single file —
the whole folder. Both editors need to see the project to resolve data paths correctly.

## Check it works

Open any assignment in `assignments/` and click **Render**. A preview should appear beside your
code. If it does, you are set up.

---

## The versions this course uses

The course materials and your computer will not have the same package versions, and they do not need
to. The slides, the recordings, and the lab pages on the course site were made with the first column.
`requirements.txt` asks for minimum versions, so your install gets newer ones. The second column is
what it installed on December 24, 2026, on a Mac with Python 3.12.14. Yours may be newer still.

| | Course materials | A new install on December 24, 2026 |
|---|---:|---:|
| Python | 3.12.14 | 3.12.14 |
| statsmodels | 0.14.6 | 0.15.0 |
| pandas | 3.0.5 | 3.1.2 |
| NumPy | 2.4.6 | 2.5.5 |
| SciPy | 1.16.3 | 1.16.3 |
| Matplotlib | 3.11.1 | 3.11.2 |
| scikit-learn | 1.9.0 | 1.10.0 |
| Prophet | 1.4.0 | 1.6.0 |
| pyGAM | 0.12.0 | 0.12.0 |
| XGBoost | 3.4.1 | 3.5.0 |
| PyTorch | 2.13.0 | 2.16.0 |
| PyMC | 6.3.1 | 6.3.2 |
| PyTensor | 3.3.8 | 3.3.8 |
| ArviZ | 1.3.0 | 1.4.0 |
| Jupyter | 1.1.1 | 1.1.1 |

The course materials were rendered with Quarto 1.11.10. One lab page, Lab 11 Part 2, is older: it was
made with Quarto 1.7.33 and PyTensor 3.3.0.

Every lab in `labs/` runs on both. Labs 1 to 6 print the same results on both. The neural network labs and the
Bayesian labs do not, because training and sampling are random, and those results move with the
version and with the computer. Quote the numbers your own run prints.

To see what you have, run `pip list`. If a lab stops with an error and one of your packages is newer
than the second column, send me the error and the output of `pip list`.

---

# Part 2 — What a `.qmd` actually is

A `.qmd` is one file holding three things.

## The YAML header

At the very top, between `---` lines:

```
---
title: "Homework 1, Part 1: Exponential Smoothing"
format:
  html:
    toc: true
---
```

This controls the output. **Leave it alone** unless an assignment says otherwise.

## Prose

Ordinary markdown. `**bold**`, `*italic*`, `# headings`, `- bullets`. This is where you write
your answers.

## Code chunks

Python between triple backticks with `{python}`:

````
```{python}
import pandas as pd
weekly = pd.read_csv("data/processed/m5_weekly.csv")
print(weekly.shape)
```
````

Output appears below the chunk when you run or render it.

## What the assignments look like

Every question has two parts you fill in:

````
```{python}
# TODO: fit SES and report test RMSE
```
````

> **Your response:** *(you write here, in your own words)*

The code chunk is for code. The **Your response** block is for your writing — and that part must
be yours, not your AI assistant's. See [AI_POLICY.md](AI_POLICY.md).

---

# Part 3 — Running and rendering

Two different things, and the distinction matters.

**Running a chunk** executes that one block so you can see its output while you work. Click the
little **▶ Run Cell** that appears above a chunk, or press `Ctrl+Shift+Enter`
(`Cmd+Shift+Enter` on Mac) with your cursor inside it.

**Rendering** runs the whole document top to bottom in a fresh session and produces the `.html`
you submit. Click **Render**, or:

```bash
quarto render submissions/hw01_part1_yourname/HW01_Part1_ETS.qmd
```

> **Why the difference matters.** While you work, you run chunks one at a time and variables pile
> up in memory. Rendering starts from nothing. **A document that works chunk-by-chunk can fail
> completely on render** — usually because something was defined in a chunk you later edited or
> deleted.
>
> Always render before you submit. It is the same discipline as restarting a notebook kernel.

---

# Part 4 — The four errors you will actually hit

## `quarto: command not found`

Quarto is not installed, or your terminal opened before you installed it. Install it, then
**close and reopen VS Code entirely**.

## `No module named 'yaml'` or "Unable to start the Jupyter kernel"

`jupyter` is not installed in the Python that Quarto is using.

```bash
pip install jupyter
```

If it persists, VS Code is probably using a different Python than your terminal. Press
`Ctrl+Shift+P` (`Cmd+Shift+P`), type **Python: Select Interpreter**, and pick the one where you
installed the packages.

## `FileNotFoundError: data/processed/m5_weekly.csv`

Your working directory is wrong. Assignments read that path relative to the **repository root**,
so you must open the repository as a folder in VS Code — not the `.qmd` on its own.

If you opened a single file, close it and use File → Open Folder instead.

## Your `.html` does not show your latest work

You edited the `.qmd` and did not re-render. This is the most common way to lose marks in this
course, and `python scripts/check_my_submission.py` checks for it specifically — it compares the
timestamps and tells you if your `.html` is older than your `.qmd`.

Render, then check, then push.

---

# Other editors

**RStudio** also renders `.qmd`, though Python environment setup takes more configuring than in
either VS Code or Positron. Workable if it is what you already have.

**Google Colab does not support `.qmd` files.** It is a notebook environment with no Quarto
installed and no way to add it. You cannot complete these assignments in Colab — please set up
VS Code or Positron instead.

---

# Going further

- **<https://quarto.org/docs/get-started/>** — official tutorial; pick your editor at the top and
  it adapts
- **<https://quarto.org/docs/computations/python.html>** — code chunks and chunk options
- **<https://quarto.org/docs/output-formats/html-basics.html>** — HTML output options
