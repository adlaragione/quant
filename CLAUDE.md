# Quant Finance Bible — working conventions

- The Bible lives in `bible/` (one `.md` per chapter, build with `python3 bible/latex/build.py`, copy `bible/latex/QuantBible.pdf` to `bible/QuantBible.pdf`).
- Work on branch `highlighted-required-theory`; commit and push after every change.
- **"Esercizi da padroneggiare" (`bible/ch98.md`)**: whenever the user asks for a deeper explanation of an exercise, ALSO add it to this file (in Italian), with:
  1. the exercise text of the point(s);
  2. a "Dati" box with all data, including results of previous points needed to solve it;
  3. the step-by-step explanation;
  4. a "Da ricordare" box.
  Then rebuild the PDF, commit and push.
- Explanations for the user are in Italian; the main theory text of the Bible is in English.
