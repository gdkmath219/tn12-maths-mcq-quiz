# Class 12 Maths MCQ Quiz — Tamil Nadu State Board

**[▶ Open the live quiz](https://gdkmath219.github.io/tn12-maths-mcq-quiz/?v=2)** · [Build a test](https://gdkmath219.github.io/tn12-maths-mcq-quiz/?v=2#test)

An interactive quiz with **all 250 one-mark MCQs** from the Tamil Nadu State Board Class 12 Mathematics textbook (English medium, Volumes 1 and 2). The quiz uses the original printed questions and answer key, hiding the textbook question numbers in the images.

| Chapter | Exercise | Questions |
|---|---|---|
| 1 Applications of Matrices and Determinants | 1.8 | 25 |
| 2 Complex Numbers | 2.9 | 25 |
| 3 Theory of Equations | 3.7 | 10 |
| 4 Inverse Trigonometric Functions | 4.6 | 20 |
| 5 Two Dimensional Analytical Geometry – II | 5.6 | 25 |
| 6 Applications of Vector Algebra | 6.10 | 25 |
| 7 Applications of Differential Calculus | 7.10 | 20 |
| 8 Differentials and Partial Derivatives | 8.8 | 15 |
| 9 Applications of Integration | 9.10 | 20 |
| 10 Ordinary Differential Equations | 10.9 | 25 |
| 11 Probability Distributions | 11.6 | 20 |
| 12 Discrete Mathematics | 12.3 | 20 |

## Features
- **Clickable answers** — select the printed answer directly in practice or test mode, including formulas and fractions.
- **Practice mode** — instant check; wrong options are disabled so you can try again, or reveal the answer. Question palette, bookmarks and keyboard control (1–4, ← →).
- **Test mode** — choose chapters, number of questions and a time limit. The maximum question count updates to match the selected chapters. Answers are checked only on submit. Score report with a per-chapter breakdown and full review.
- **My mistakes / Bookmarked** lists, test history and progress saved in the browser.
- Works on desktop, tablet and phone; open `index.html` directly — no server needed.

## Rebuilding the questions
`js/choices.js` maps each question ID to the prompt height and four answer rectangles in the original PNG's pixel coordinates. If a rebuilt image changes layout, update its rectangles and any masks for overlapping lines.

`tools/extract.py` crops every question from the textbook PDFs and reads the answer grids (needs Python with PyMuPDF and Pillow):
```
py tools/extract.py           # writes questions/*.png and js/data.js
py tools/sheets.py OUT_DIR    # contact sheets for visual checking
```

## Tests
```
npm i playwright-core   (in any temp folder; set NODE_PATH to its node_modules)
node tests/e2e.js       # headless Microsoft Edge: all 250 answers, practice, test, mobile layout
```
