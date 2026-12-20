# Forensiq — Major Project Proposal (LaTeX)

**Forensiq: An AI-Assisted Framework for Multi-Source Digital Evidence Correlation and Investigation**
Major Project Proposal, Department of Electronics and Computer Engineering, National College of Engineering (IOE, Tribhuvan University).

Format follows the supplied NCE/IOE Major Project Proposal LaTeX template.

## Compile

Requires XeLaTeX (the template uses `fontspec` + Times New Roman) and BibTeX:

```sh
xelatex main
bibtex main
xelatex main
xelatex main
```

The compiled output is `main.pdf` (30 pages). Build artifacts (`main.aux`, `main.bbl`,
`main.log`, `main.toc`, etc.) are listed in `.gitignore`.

Quick alternative with latexmk:

```sh
latexmk -xelatex main.tex
```

## Layout

```
Forensiq/
├── main.tex                          # preamble, front matter, chapter includes, bibliography
├── titlepage.tex                     # cover page (student names/roll numbers are placeholders)
├── ref.bib                           # 28 BibTeX entries (all cited in text)
├── chapters/
│   ├── introduction.tex              # Ch 1 Introduction
│   ├── literature_review.tex         # Ch 2 Literature Review (Related Work, Related Theory, Summary)
│   ├── proposed_methodology.tex      # Ch 3 Proposed Methodology (feasibility → data collection → testing)
│   ├── proposed_experimental_setup.tex # Ch 4 Proposed Experimental Setup and evaluation design
│   ├── time_schedule.tex             # Ch 5 placeholder only (Gantt chart intentionally not generated)
│   └── expected_output.tex           # Ch 6 Expected Output + Conclusion
├── figures/                          # editable TikZ, black and white
│   ├── architecture.tex              # Fig 3.1 Overall system architecture
│   ├── dfd_level0.tex                # Fig 3.2 DFD Level 0 (context)
│   ├── dfd_level1.tex                # Fig 3.3 DFD Level 1 (8 processes, 7 data stores)
│   └── synthetic_data.tex            # Fig 3.4 Synthetic data collection & evaluation workflow
├── Images/
│   └── ncelogo.jpg                   # logo from the university template
├── AGENTS.md                         # template pattern notes for future agent sessions
├── REFERENCE_VERIFICATION.md         # per-source verification details and flags
├── CHECKLIST.md                      # what is verified / what needs student or supervisor input
├── prompt.txt                        # original master prompt (reference)
└── .gitignore
```

## Key facts

- Layout preserved from the template: A4, left margin 1.5in, others 1in, 12pt Times New Roman,
  1.5 line spacing, `titlesec` chapter style, roman front matter from page ii, arabic from Introduction.
- Chapter 3 has 14 sections; detailed requirements, format support and technology stack are
  compressed into prose/tables where possible to fit the 30-page target without dropping topics.
- Bibliography: `natbib` + `unsrt` (numeric, IEEE-like), `\cite` keys in `ref.bib`.
- All figures are editable TikZ and monochrome; no external image-generation tools were used.
- **Placeholders to fill before submission**: student names and registration numbers in `titlepage.tex`.
- **Deliberately omitted**: Gantt chart / schedule dates (Chapter 5 is a placeholder), per instructions.
- **Evaluation**: synthetic data only; no results, accuracy values or claims of completed implementation.

## Before submission

See `CHECKLIST.md` and `REFERENCE_VERIFICATION.md`. At minimum:

1. Fill student names and registration numbers in `titlepage.tex`.
2. Confirm the two flagged bibliographic details in `REFERENCE_VERIFICATION.md`
   (IJRASET author order; Ester et al. page range).
3. Add the Gantt chart to Chapter 5 separately when ready.
4. Recompile and visually check the final PDF.
