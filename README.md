# CCSFEN1L-LAB-TeamErinyes

Centralized team repository for CCSFEN1L (Software Engineering Laboratory)
covering the full term.

## Laboratory Information

- **Course:** CCSFEN1L, Software Engineering Laboratory
- **Academic Year:** 2026-2027
- **Term:** 2nd Term
- **Team:** Team Erinyes
- **Repository:** https://github.com/Chiska260/CCSFEN1L-LAB-TeamErinyes

## Team Members

| Name | GitHub Username | Role |
|---|---|---|
| Munar, Franchesca Cassandra C. | Chiska260 | Project Leader & Environment Testing |
| Cinco, Raju Miguel | raj-student-dev | Documentation & Environment Testing |
| Asidao, Justin Aquiles | justinasidao | Quality Assurance |

## Repository Overview

This repository holds our team's laboratory activities, documentation,
environment checks, and outputs for Software Engineering Laboratory.
Every lab and every written submission goes through this repository.

## Repository Structure

```text
CCSFEN1L-LAB-TeamErinyes/
├── .gitignore        # Python ignore rules
├── LICENSE           # MIT license
├── README.md         # Team information and repository rules
├── CHARTER.md        # Team charter (Lecture Lesson 1)
├── TOPIC_BANK.md     # Running list of thesis ideas, one entry per lab
├── docs/             # Written submissions and proposal drafts
│   └── topic_bank_submission.tex   # Midterm Topic Bank submission (LaTeX)
└── labs/             # One folder per lab
    ├── lab01/        # Lab 01: paradigm scan and toolchain setup
    │   ├── env_check.py
    │   └── <surname>_cpu / _gpu / _local .png
    ├── lab02/        # Lab 02: classical machine learning pipeline
    │   ├── load_dataset.py
    │   ├── data.csv
    │   ├── lab02.ipynb
    │   └── REPORT.MD
    └── lab03/        # Lab 03: deep learning and vision
        ├── lab03.ipynb
        ├── demo.ipynb
        ├── REPORT.MD
        ├── images/
        └── resnet18_finetuned.pt
```

Later labs go in `labs/lab04/`, `labs/lab05/`, and so on. The CIFAR-10
download for Lab 03 (`labs/lab03/cifar/`) is ignored by Git.

## Lab Progress

| Lab | Topic | Status |
|---|---|---|
| Lab 01 | Paradigm scan and toolchain setup | [x] Screenshots and topic ideas |
| Lab 02 | Classical machine learning pipeline | [x] Script, data, notebook, report |
| Lab 03 | Deep learning and vision | [x] Notebook, demo, report, saved model |
| Midterm | Topic Bank submission | [x] LaTeX source in `docs/` |

**Screenshot naming (Lab 01):** use your surname in lowercase, for example
`munar_cpu.png`, `munar_gpu.png`, `munar_local.png`.

## Midterm Laboratory Examination: Topic Bank Submission

For the midterm we picked our three strongest ideas from `TOPIC_BANK.md`,
ranked them, and wrote each one up in the instructor's LaTeX template.
The source file is `docs/topic_bank_submission.tex`.

| Rank | Idea | Source lab | Interest | Feasibility |
|---|---|---|---|---|
| 1 | Bantay-Sunog: fire risk map and hotspot watch for Calamba City | Lab 02 | 4 | 3 |
| 2 | Pocket Almanac: offline poisonous plant checker for hikers | Lab 03 | 4 | 4 |
| 3 | Hintay: campus queue wait-time estimator and demand forecaster | Lab 02 | 3 | 4 |

Bigkas (the Filipino text-to-speech front end) stays in `TOPIC_BANK.md`
as an extra idea that did not make the top three.

**To compile the PDF:**

```bash
cd docs
pdflatex topic_bank_submission.tex
pdflatex topic_bank_submission.tex
```

Run it twice so the footer shows "Page X of 5". The template uses no extra
packages, so any standard LaTeX install (or Overleaf) works. If you add the
signature images, include the `graphicx` package first.

## Collaboration Rules

1. Never push directly to `main`. It is protected.
2. Create a separate branch for each task.
3. Submit changes through Pull Requests (PRs).
4. Every PR needs at least one approving review from a teammate.
5. You cannot approve or merge your own PR.
6. Use descriptive commit messages.
7. Keep files organized in their appropriate folders.
8. Delete the branch after it is merged.

## Branch Naming

Format: `category/what-change-in-structure`

| Category | Use for | Example |
|---|---|---|
| `setup/` | Repository structure and setup | `setup/add-repository-structure` |
| `lab/` | Adding lab folders and files | `lab/add-lab03-folder` |
| `docs/` | README, reports, topic bank, submissions | `docs/add-topic-bank-submission` |
| `fix/` | Corrections | `fix/lab02-report-filename` |

Use lowercase and `-` between words. Branch names must not contain spaces.

## Commit Message Examples

- `Add dataset loading script for Lab 02`
- `Add Lab 02 notebook and report`
- `Add Lab 03 notebook and demo`
- `Add Topic Bank submission (.tex) to docs`

## Workflow

```bash
git switch main
git pull
git switch -c <category>/<what-change>
# make your changes
git add <files>
git commit -m "Describe what you changed"
git push -u origin <category>/<what-change>
```

Then open a Pull Request on GitHub, ask a teammate to review and approve it,
merge it, and delete the branch.

## Pull Request Checklist

- [ ] The branch was created from an up-to-date `main`
- [ ] The title and description explain the change
- [ ] Files are in the correct folder
- [ ] A teammate other than the author has approved it

## Running the Lab Code

```bash
pip install ucimlrepo pandas matplotlib scikit-learn
python labs/lab02/load_dataset.py
```

Lab 03 also needs PyTorch and torchvision (`pip install torch torchvision`)
and runs best on a Colab GPU. Open the notebooks in VS Code, Jupyter, or
Google Colab and use **Run All** to check that they run top to bottom.

## Submission

- **Repository:** https://github.com/Chiska260/CCSFEN1L-LAB-TeamErinyes
- **Tag format:** `labNN-final`, for example `lab01-final`

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).