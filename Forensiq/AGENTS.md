# Forensiq — LaTeX Proposal Context

Memory file for agents writing the Forensiq major project proposal. Follow the
IOE / National College of Engineering (NCE) proposal format exactly as defined by
`../Major Project Proposal Template/`. Do not invent a new layout.

## Source of truth

- Template: `../Major Project Proposal Template/main.tex`, `titlepage.tex`, `ref.bib`
- Images: `../Major Project Proposal Template/Images/` (`ncelogo.jpg`, `blockdiagram.jpg`)
- Rendered reference: `../Major Project Proposal Template/main.pdf`

## Current project layout

```
Forensiq/
  AGENTS.md                        <- this file
  README.md                        <- structure + compile instructions
  REFERENCE_VERIFICATION.md        <- per-source verification + flags
  CHECKLIST.md                     <- verified items + open student/supervisor actions
  main.tex                         <- preamble, front matter, \input chapters, bibliography
  titlepage.tex                    <- cover page (student names/rolls are placeholders)
  ref.bib                          <- 28 verified entries, keys authorYYYYkeyword
  chapters/
    introduction.tex               <- Ch1
    literature_review.tex          <- Ch2 (2.1 Related Work, 2.2 Related Theory, 2.3 Summary)
    proposed_methodology.tex       <- Ch3 (3.1 Feasibility ... 3.14 Model Testing)
    proposed_experimental_setup.tex<- Ch4 (environment, dataset, testing, metrics, scenarios)
    time_schedule.tex              <- Ch5 placeholder only (no Gantt per prompt)
    expected_output.tex            <- Ch6 deliverables + 6.4 Conclusion
  figures/
    architecture.tex               <- TikZ Fig 3.1
    dfd_level0.tex                 <- TikZ Fig 3.2
    dfd_level1.tex                 <- TikZ Fig 3.3
    synthetic_data.tex             <- TikZ Fig 3.4
  Images/ncelogo.jpg
  .gitignore
```

Status: compiles clean with XeLaTeX + BibTeX (30 pages, no errors, no undefined refs,
no overfull boxes). `AGENTS.md` figure rule: only these 4 diagrams exist; do not add
per-module diagrams. Prompt `prompt.txt` is the authoritative spec (note: its claim that
MapleTrace has no licence was disproved; MIT licence verified).

## Build

- Engine: **XeLaTeX** (required — `fontspec` + Times New Roman). `pdflatex` will fail.
- Compile: `xelatex main.tex && bibtex main && xelatex main.tex && xelatex main.tex`
- Bib style: `\bibliographystyle{unsrt}` (unsrt = citation order, matches IEEE-style numeric refs).
- Fonts: `\setmainfont{Times New Roman}` must resolve locally.

## Preamble pattern (keep order)

```latex
\documentclass[12pt]{report}
\usepackage{xcolor}
\usepackage[utf8]{inputenc}
\usepackage{natbib}
\usepackage[a4paper,left=1.5in,right=1.0in,top=1in,bottom=1in]{geometry}
\usepackage{float}
\linespread{1.5}
\usepackage{graphicx}
\usepackage{rotating}
\usepackage{amsmath}
\usepackage{titlesec}
\usepackage{fontspec}
\setmainfont{Times New Roman}
\titlespacing*{\chapter}{-15pt}{0pt}{15pt}
\titlespacing*{\section}{0pt}{0pt}{5pt}
\titlespacing*{\subsection}{0pt}{5pt}{5pt}
\titleformat{\chapter}[hang]
  {\normalfont\Large\bfseries\MakeUppercase}
  {\chaptertitlename\ \thechapter.}{1em}{}
\renewcommand{\chaptername}{}
\graphicspath{{Images/}}
```

Key formatting facts:
- 12pt `report` class, A4, left margin 1.5in, others 1in, line spacing 1.5.
- Chapters render as `CHAPTERNAME 1. TITLE` in ALL CAPS bold `\Large`.
  `\renewcommand{\chaptername}{}` blanks the "Chapter" word, so output is `1. INTRODUCTION`.
- Front matter is roman numerals starting at page 2 (`\pagenumbering{roman}`, `\setcounter{page}{2}`).
- Arabic numbering restarts at 1 on the Introduction chapter (`\pagenumbering{arabic}`).
- Graphics path is `Images/` — when adding figures use `\includegraphics{name.jpg}`,
  NOT `Images/name.jpg` (template's own example double-prefixes the path; fix it, don't copy it).

## Document order (do not reorder)

1. `\input{titlepage}` — cover page, no numbering
2. Acknowledgments — `\chapter*` + `\addcontentsline{toc}{chapter}{\numberline{}Acknowledgements}`
   (note the deliberate `Acknowledgements` spelling in the TOC line vs `Acknowledgments` heading — keep as template)
3. `\tableofcontents`
4. `\listoffigures` + add to TOC as `List of Figures`
5. `\listoftables` + add to TOC as `List of Tables`
6. List of Abbreviations — `\chapter*` + TOC entry, two-column `tabular}{c l}`,
   bold acronym left, meaning right, alphabetical order
7. Ch 1 Introduction — `\section{Background}`, `\section{Problem statements}`, `\section{Objectives}`, `\section{Scope}`
8. Ch 2 Literature Review — `\section{Related work}`, `\section{Related Theory}`
9. Ch 3 Proposed Methodology — `\section{Feasibility Study}`, `\section{Requirement Analysis}`,
   `\section{Data Collection}`, `\section{Proposed System Design}`, `\section{Model Testing}`, plus extra sections as needed
10. Ch 4 Proposed Experimental Setup (if any) — hardware specs, interfacing, power, cost estimation (required for BEI)
11. Ch 5 Time Schedule — Gantt chart
12. Ch 6 Expected Output
13. References — `\addcontentsline{toc}{section}{References}`, `\renewcommand{\bibname}{References}`,
    `\bibliographystyle{unsrt}`, `\bibliography{ref}`

Chapter titles are sentence case in source (`\chapter{Literature Review}`); the
`titlesec` config uppercases them automatically. Never hand-write ALL CAPS.

## Section content conventions

- Introduction: brief background + overview, problem statement, scope & objectives.
  Few/no figures. Citation required in Background. Motivation = why this project.
- Objectives: `itemize`, each item starts with an action verb ("To design…", "To implement…").
  No generic objectives.
- Literature Review: published journal/article/report work, ends in a research gap.
  One sentence per source in own words, cited. IEEE style citations required.
- Methodology: feasibility study → requirement analysis → data collection → system design → testing.
  Must include a System Architecture Block Diagram and a Methodology Flowchart covering
  problem identification through deployment and evaluation.
- Data Collection: source + preparation process, usually with a table.

## Citations & references

- Use `\cite{key}`; keep keys `authorYYYYkeyword` (template style: `lu2023health`, `nalluri2023building`).
- Store entries in `ref.bib`, plain BibTeX `@article`/`@inproceedings`/`@book`.
- IEEE-style numeric output; `unsrt` orders by first citation.

## Reusable snippets

Table:

```latex
\begin{table}[H]
  \caption{Example LaTeX Table}
  \label{tab:example}
  \small
  \centering
  \begin{tabular}{|l|c|c|r|}
  \hline
  \textbf{Header 1} & \textbf{Header 2} & \textbf{Header 3} & \textbf{Header 4} \\
  \hline
  Item 1 & Item 2 & Item 3 & Item 4 \\
  \hline
  \end{tabular}
\end{table}
```

Figure:

```latex
\begin{figure}[htb]
  \centering
  \includegraphics[width=\textwidth]{blockdiagram.jpg}
  \caption{Proposed Diagram of System}
  \label{fig:proposed-model}
  \end{figure}
```

Reference a figure with `\ref{fig:proposed-model}` and always describe every figure in text.
Avoid spaces in labels (template's `\label{fig: proposed model}` is a bug — use hyphens).

## Title page pattern

`titlepage.tex` is a `titlepage` environment, `\begin{center}`, `\vspace*{1cm}`,
NCE logo at `height=1.5in`, then `\MakeUppercase{\large{...}}` block containing:

```
TRIBHUWAN UNIVERSITY
INSTITUTE OF ENGINEERING
NATIONAL COLLEGE OF ENGINEERING

A
Major Project Proposal
On
"<Title of project>"        <- \textbf{``...''}

Submitted By:
NAME OF STUDENT (NCE080BCT001)   <- one line per member, roll numbers in parens
...

Submitted To:
Department of Electronics & Computer engineering

Lalitpur, Nepal
December, 2026
```

## Gotchas

- `inputenc` is ignored under XeLaTeX — harmless warning, keep for portability.
- `fontspec` breaks `pdflatex`; if a build must use pdfLaTeX, drop `fontspec`/`\setmainfont`.
- `main.aux/.bbl/.toc/.log` etc. in the template dir are build artifacts, not sources.
- Template prose is instructional placeholder text ("Write down…", "If any") — replace it,
  but keep heading names and order.
- If copying the template into `Forensiq/`, copy `main.tex`, `titlepage.tex`, `ref.bib`,
  and `Images/`; do not copy `.aux/.log/.xdv/.fls/.fdb_latexmk/.toc/.lof/.lot/.bbl/.blg`.
