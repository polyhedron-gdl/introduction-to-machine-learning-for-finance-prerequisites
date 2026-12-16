# Authoring notes

## Chapter template

**Stay close to the 2026 material.** Each chapter is built from the 2026 slides, notebooks and spoken texts listed in the map below, keeping their text, examples and order. Only light editing: typos, outdated links, small factual corrections, Markdown formatting. Any new example or new text is proposed to Giovanni first and is marked in the chapter's source comment.

Every chapter has:

1. `## What you will learn {.unnumbered}`: 3 to 6 objectives, each a verb.
2. A `callout-note` titled **Where you will meet this in the course**, naming the lesson.
3. The 2026 text and code.
4. `## References and credits {.unnumbered}`, including the sources the 2026 material was adapted from.

Chapter 2 is the reference example.

## Conventions

- Real data are read from saved files in `data/`; nothing is downloaded while the book is built.
- Invented or simulated numbers are declared as such in the text; random generators always get a fixed seed.
- `plt.show()` at the end of every figure; clean figures, no decorative annotations.
- Each chapter file starts with an HTML comment that lists its sources in the 2026 edition of the course.

## Map to the 2026 material

| Chapter | 2026 source |
|---|---|
| 1 The working environment | 1.1 Working Environment; 1.2 Library Management; nb-lesson-1-2 |
| 2 NumPy and Matplotlib | python-for-ml-tutorial (NumPy, Matplotlib) |
| 3 pandas | python-for-ml-tutorial (pandas); 1.2 Introduction to Pandas; nb-lesson-1-2 appendix |
| 4 Getting financial data | 1.2 pandas-datareader, FRED, Yahoo Finance; nb-lesson-1-2 |
| 5 First analyses of financial data | 1.2 Computing Returns, Technical Indicators, Practical Applications |
| 6 What machine learning is | 1.1 What is Machine Learning, Types of Models; spoken texts 1-1; chapter1_clean |
| 7 The machine learning process | 1.1 The Machine Learning Process |
| 8 Data preprocessing | 2.1 (general parts); nb-lesson-2-1; spoken texts 2-1 |
| 9 Training, validation and testing | 2.2; nb-lesson-2-2 |
| 10 The scikit-learn way of working | nb-lesson-2-2; nb-lesson-2-1 appendix; case-study (structure only) |
| 11 Linear regression and regularisation | 3.1; nb-lesson-2-2; nb-lesson-3-1 (Iowa removed) |
| 12 Logistic regression | 3.1; nb-lesson-3-1 |
| 13 Decision trees | 3.2 (without ensembles); nb-lesson-3-2 |
| A More on clustering | 4.1 (parts not used in Lesson 5); nb-lesson-5-0 |
| B Perceptron and support vector machines | 4.2 |
