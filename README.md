# Foundations for Machine Learning in Finance

Companion book to the course *Introduction to Machine Learning for Finance* (University of Bologna, Master's degree in Quantitative Finance, 2027 edition). It collects the prerequisites that are not taught in class: Python and financial data, machine learning foundations, and the models the course builds on.

The book is written with [Quarto](https://quarto.org). Every push to `main` rebuilds it and publishes it on GitHub Pages.

## Build it locally

```bash
pip install -r requirements.txt
quarto preview        # live preview in the browser
quarto render         # full build into _book/
```

Code results are stored in `_freeze/` (Quarto's "freeze" option): a chapter's code is run again only when that chapter changes. Commit `_freeze/` together with the chapter.

See `AUTHORING.md` for the chapter template and the map to the 2026 course material.
