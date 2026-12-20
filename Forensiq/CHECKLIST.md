# Final Checklist

Verified during this build (December 2026):

- [x] Project compiles with XeLaTeX + BibTeX; final PDF generated (30 pages).
- [x] Zero LaTeX errors, zero undefined citations/references, zero overfull boxes in the
      final pass.
- [x] University template formatting preserved: A4, margins (left 1.5in), 12pt Times New
      Roman, 1.5 spacing, `titlesec` chapter format, roman → arabic page numbering.
- [x] Front matter: title page, acknowledgments, abstract, TOC, list of figures, list of
      tables, list of abbreviations (alphabetical).
- [x] Chapters follow the template order: Introduction, Literature Review, Proposed
      Methodology, Proposed Experimental Setup, Time Schedule (placeholder), Expected
      Output; Conclusion is a section of Chapter 6.
- [x] All four diagrams are editable TikZ, black and white, captioned, labelled and
      referenced in the text: architecture, DFD Level 0, DFD Level 1, synthetic data
      workflow. No diagram images, screenshots or external generators.
- [x] DFD Level 1 is consistent with the Level 0 context: same external entities noted,
      original evidence (D3) separated from metadata/normalized records (D2), AI process
      (7.0) retrieves evidence only through defined flows, audit store D6 and vector index D7.
- [x] Architecture is a modular monolith with background workers; no microservices,
      Kafka/Redis/Kubernetes or dedicated graph database.
- [x] Synthetic-data-only strategy: no public forensic data sets used as project input;
      CFReDS mentioned only as background and explicitly not a project input; ground truth
      isolated from the operational pipeline.
- [x] No research questions, hypotheses or entity-resolution error-propagation experiments.
- [x] No fabricated results, accuracy percentages, statistics or claims that the system is
      already implemented.
- [x] No Gantt chart, invented dates or project calendar (Chapter 5 placeholder only).
- [x] All 28 BibTeX entries cited; every citation key resolves; reference metadata verified
      via OpenAlex/DOI records or live pages (see `REFERENCE_VERIFICATION.md`).
- [x] Evaluation metrics (test pass rate, processing success rate, precision, recall, F1,
      citation validity, unsupported claim rate, processing time) included with definitions
      and equations, tied to the objectives.
- [x] MapleTrace licence claim corrected: MIT License verified in the repository.
- [x] I-IDFIF described accurately as an unverified preprint with no validated system.

Still requires student or supervisor action:

- [ ] Fill student names and registration numbers in `titlepage.tex` (currently clearly
      marked placeholders).
- [ ] Confirm flagged reference details in `REFERENCE_VERIFICATION.md` (IJRASET author
      order, Ester et al. page range, JDFSL volume/pages, Li et al. citation year).
- [ ] Add the Gantt chart / time schedule to `chapters/time_schedule.tex` when prepared.
- [ ] Confirm the exact wording of the title and "Forensiq" expansion with the supervisor.
- [ ] Re-read full texts of key papers before submission so every sentence-level claim is
      supported by the original wording.
- [ ] Optionally add supervisor name to the title page if required by the department.
- [ ] Recompile after edits and visually check the final PDF (figures and tables).
