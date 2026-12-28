# Notebook Template & Authoring Guide

Every lesson notebook in `notebooks/` must follow a consistent, deeply explanatory Machine Learning structure so learners build solid intuition, mathematical literacy, and leak-free `scikit-learn` engineering habits.

---

## Naming Convention

- Use zero-padded two-digit prefixes and `snake_case`:
  - `notebooks/<MM>_<module_name>/<NN>_<topic_name>.ipynb`
  - Example: `notebooks/04_evaluation_validation_and_pipelines/02_sklearn_pipelines_and_column_transformer.ipynb`
- Avoid spaces, accents, or uppercase letters in filenames.

---

## Required Notebook Sections

### 1. Header & Learning Objectives (Markdown)
- `# <NN> — <Topic Title>`
- Short 2–3 sentence introduction explaining **what** ML concept/algorithm is covered and **why** it matters in practice.
- **Learning Objectives** (bullet list of 3–5 concrete takeaways).
- **Official Documentation** links to `https://scikit-learn.org/stable/...` and relevant theory references.

### 2. Conceptual Intuition & Mathematical Formulation (Markdown)
- Be **verbose and deeply explanatory**: explain *what* problem the method solves, *why* it works geometrically or statistically, and *when* to choose it over alternatives.
- Present key equations in clean LaTeX (`$...$` and `$$...$$`) and map each symbol to Python variable names.

### 3. Guided Python Implementation & Visual Diagnostics (Markdown + Code)
- 3–6 progressive subsections moving from minimal intuition (or from-scratch NumPy) → leak-free `scikit-learn` `Pipeline` → diagnostic visualizations.
- Keep each code cell focused on **one concept** with explanatory prose before/after the cell.
- Use **explicit random seeds** (`random_state=42`, `np.random.default_rng(42)`) and **100% offline datasets** (`sklearn.datasets.load_*` / `make_*` or tracked files in `data/sample/`).
- Include clear, labeled `matplotlib` plots (titles, axis labels, legends, gridlines).

### 4. Common ML Pitfalls & Best Practices (Markdown + optional Code)
- Highlight 2–3 frequent ML mistakes (e.g., fitting scalers/imputers before train/test split, tuning hyperparameters on the test set, using accuracy on imbalanced data, ignoring feature scaling for distance/linear models).
- Show the clean, leak-free fix.

### 5. Practice Exercises (2–3 Exercises)
- Add a clear `## Practice Exercises` heading.
- Include **2 or 3 exercises** ordered from warm-up to applied challenge:
  - **Exercise 1 (Warm-up):** Direct application of the core algorithm or metric.
  - **Exercise 2 (Applied):** Hyperparameter/preprocessing comparison or edge case.
  - **Exercise 3 (Challenge — recommended):** End-to-end mini modeling & diagnostic task.
- Provide a starter code cell (`# Your code here`) under each exercise.

### 6. Solutions (at the bottom of the notebook)
- Add a `## Solutions` section separated by a horizontal rule (`---`) so learners can attempt the exercises first.
- Include clean, working, PEP 8-compliant reference solutions with `assert` / `np.isclose` sanity checks that execute without errors.

### 7. Summary & Next Steps (Markdown)
- 3–5 bullet-point recap of key concepts, trade-offs, and `scikit-learn` APIs covered.
- Link to the next notebook in the module.

---

## Execution & Quality Checklist

Before committing any notebook:
- [ ] Runs cleanly top-to-bottom on a fresh kernel with zero errors (`Restart & Run All`) and zero live network dependencies.
- [ ] All stochastic steps use explicit seeds (`random_state=42` / `np.random.default_rng(42)`).
- [ ] Zero data leakage (all preprocessing fitted only on training folds / inside `Pipeline`).
- [ ] All code follows PEP 8 (clear variable names, no unused imports).
- [ ] No absolute machine-specific file paths (use `pathlib.Path` relative to `data/sample/` or `data/output/`).
- [ ] Contains **2–3 exercises** and working, verified **solutions**.
