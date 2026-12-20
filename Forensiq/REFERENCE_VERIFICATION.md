# Reference Verification Report

Verification method: metadata for each DOI was retrieved from OpenAlex
(`api.openalex.org/works/doi:...`) in December 2026; non-DOI sources were
checked against the live page/URL. "Verified" means the cited metadata matched
the index record. Full texts were **not** read for every paper; claims made in
the proposal are limited to title/abstract-level statements and general
descriptions that the cited work supports. No statistics, accuracy numbers or
specific experimental results are attributed to any source.

## Summary

- 29 entries in `ref.bib`; all are cited and all 29 appear in the `.bbl`.
- No fabricated authors, DOIs, venues or findings were introduced.
- All DOI metadata below was retrieved successfully except where flagged.

## Entry-by-entry

| Key | Source | Verified metadata | Status / notes |
|---|---|---|---|
| `kent2006guide` | Kent, Chevalier, Grance, Dang — *Guide to Integrating Forensic Techniques into Incident Response*, NIST SP 800-86, 2006 | NIST CSRC page `csrc.nist.gov/pubs/sp/800/86/final` returned HTTP 200 | Verified (report, no DOI) |
| `casey2011digital` | Casey — *Digital Evidence and Computer Crime*, 3rd ed., Academic Press, 2011 | OpenAlex lists the book series/author; 2nd ed. (2004) and 3rd ed. records exist | Verified at book level; edition/year to confirm from physical copy if required |
| `kohn2013integrated` | Köhn, Eloff, Eloff — *Integrated digital forensic process model*, Computers & Security 38:103–115, 2013 | DOI `10.1016/j.cose.2013.05.001`; authors Michael Köhn, Mariki M. Eloff, Jan H. P. Eloff | Verified. BibTeX uses "Köhn" (correct diacritic); OpenAlex confirms |
| `shah2017protecting` | Shah, Saleem, Zulqarnain — *Protecting Digital Evidence Integrity and Preserving Chain of Custody*, JDFSL, 2017 | DOI `10.15394/jdfsl.2017.1478`; authors/journal/year verified | **Flag**: volume/issue/pages not exposed by the DOI record, so they are omitted from BibTeX. Add if required by supervisor |
| `nistcftt` | NIST Computer Forensics Tool Testing (CFTT) program page | `nist.gov/.../computer-forensics-tool-testing-program-cftt` returned HTTP 200 | Verified (web resource, no DOI) |
| `nistcfreds` | NIST Computer Forensic Reference Data Sets (CFReDS) | `cfreds.nist.gov` returned HTTP 200 | Verified (web resource). Used only as background, not a project input |
| `horsman2021dataset` | Horsman, Lyle — *Dataset construction challenges for digital forensics*, FSI:DI 38:301264, 2021 | DOI `10.1016/j.fsidi.2021.301264`; authors/year/journal/volume/pages verified | Verified. Note: prompt listed "Lyle and Horsman (2021)"; published author order is Horsman then Lyle |
| `horsman2024template` | Horsman — *A template for creating and sharing ground truth data in digital forensics*, J Forensic Sci 69(4):1456–1466, 2024 | DOI `10.1111/1556-4029.15524`; all fields verified | Verified |
| `binette2022almost` | Binette, Steorts — *(Almost) all of entity resolution*, Science Advances 8(12):eabi8021, 2022 | DOI `10.1126/sciadv.abi8021`; all fields verified | Verified |
| `diesner2015impact` | Diesner, Evans, Kim — *Impact of Entity Disambiguation Errors on Social Network Properties*, ICWSM 9(1):81–90, 2015 | DOI `10.1609/icwsm.v9i1.14630`; authors/title/venue/volume/pages verified | Verified |
| `christen2012data` | Christen — *Data Matching*, Springer, 2012 | DOI `10.1007/978-3-642-31164-2`; title/authors/year verified | Verified (book) |
| `papadakis2020blocking` | Papadakis, Skoutas, Thanos, Palpanas — *Blocking and Filtering Techniques for Entity Resolution: A Survey*, ACM CSUR 53(2):1–42, 2020 | DOI `10.1145/3377455`; all fields verified | Verified |
| `kaplan2022practical` | Kaplan, Betancourt, Steorts — *A Practical Approach to Proper Inference with Linked Data*, The American Statistician 76(4):384–393, 2022 | DOI `10.1080/00031305.2022.2041482`; all fields verified | Verified |
| `nor2023improving` | Nor, Abuhmida, Llewellyn — *Improving Digital Forensic Investigations through Automated User Entity Correlation*, IJRASET 11(5):991–1001, 2023 | DOI `10.22214/ijraset.2023.51446`; title/journal/volume/issue/pages/year verified | **Flag**: OpenAlex author order is Nor, Abuhmida, Llewellyn; the master prompt listed Abuhmida, Llewellyn, Nor. BibTeX follows the OpenAlex order — confirm against the published PDF before submission |
| `li2022survey` | Li, Sun, Han, Li — *A Survey on Deep Learning for Named Entity Recognition*, IEEE TKDE 34(1):50–72, 2022 | DOI `10.1109/TKDE.2020.2981314`; authors/title/journal verified; OpenAlex year 2020 (early access) | **Flag**: year/volume/pages use the 2022 print issue (34(1):50–72). Confirm if a different citation year is required |
| `silalahi2023transformer` | Silalahi, Ahmad, Studiawan — *Transformer-Based Named Entity Recognition on Drone Flight Logs to Support Forensic Investigation*, IEEE Access 11:3257–3274, 2023 | DOI `10.1109/ACCESS.2023.3234605`; all fields verified | Verified |
| `hagberg2008exploring` | Hagberg, Schult, Swart — *Exploring Network Structure, Dynamics, and Function using NetworkX*, SciPy 2008, 11–15 | DOI `10.25080/TCWV9851`; authors/title/venue/year/pages verified | Verified |
| `hargreaves2012automated` | Hargreaves, Patterson — *An automated timeline reconstruction approach for digital forensic investigations*, Digital Investigation 9:S69–S79, 2012 | DOI `10.1016/j.diin.2012.05.006`; all fields verified | Verified |
| `breitinger2025sok` | Breitinger, Studiawan, Hargreaves — *SoK: Timeline based event reconstruction for digital forensics…*, FSI:DI 53:301932, 2025 | DOI `10.1016/j.fsidi.2025.301932`; all fields verified | Verified |
| `lee2025dfgraph` | Lee, Lim, Jin, Min, Kim — *DF-graph: Structured and explainable analysis of communication data for digital forensics*, FSI:DI 54:301981, 2025 | DOI `10.1016/j.fsidi.2025.301981`; all fields verified | Verified. Capabilities attributed in the comparison table are limited to what the title/abstract states; other cells marked not documented |
| `ester1996density` | Ester, Kriegel, Sander, Xu — *A Density-Based Algorithm for Discovering Clusters in Large Spatial Databases with Noise*, KDD-96, 1996 | OpenAlex confirms title, authors, year and venue; no DOI | **Flag**: page range 226–231 is the commonly cited KDD-96 range; confirm against proceedings index. No DOI exists |
| `liu2008isolation` | Liu, Ting, Zhou — *Isolation Forest*, ICDM 2008, 413–422 | DOI `10.1109/ICDM.2008.17`; all fields verified | Verified |
| `he2021survey` | He et al. — *A Survey on Automated Log Analysis for Reliability Engineering*, ACM CSUR 54(6):1–37, 2021 | DOI `10.1145/3460345`; all fields verified | Verified |
| `reimers2019sentence` | Reimers, Gurevych — *Sentence-BERT*, EMNLP-IJCNLP 2019, 3980–3990 | DOI `10.18653/v1/D19-1410`; all fields verified | Verified |
| `lewis2020retrieval` | Lewis et al. — *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*, NeurIPS 33:9459–9474, 2020 | DOI `10.48550/arXiv.2005.11401`; authors/title/venue/pages verified | Verified. DOI resolves to the arXiv record; NeurIPS 2020 publication confirmed by index |
| `gao2023retrieval` | Gao et al. — *Retrieval-Augmented Generation for Large Language Models: A Survey*, arXiv:2312.10997, 2023 | DOI `10.48550/arXiv.2312.10997`; authors/title/year verified | Verified. **Preprint** (not peer-reviewed); described cautiously as a survey in the text |
| `wickramasekara2025exploring` | Wickramasekara, Breitinger, Scanlon — *Exploring the potential of large language models for improving digital forensic investigation efficiency*, FSI:DI 52:301859, 2025 | DOI `10.1016/j.fsidi.2024.301859`; authors/title/venue/volume/year verified | Verified. Note DOI year segment is 2024; article appears in 2025 volume 52 |
| `gorwade2026iidfif` | Gorwade, Kalantre — *I-IDFIF: A Provenance-Aware and Explainable Framework for Multi-Source Digital Forensic Investigation*, 2026 | DOI `10.13140/RG.2.2.16173.45289`; index confirms title, authors, year | **Flag**: ResearchGate preprint, not verified as peer-reviewed; full text not retrieved. The proposal describes it only at the level of its stated goals and explicitly labels it as a preprint with no validated system |
| `mapletrace2026` | MapleTrace — GitHub repository `meizuflux/hackprinceton-f26` | Repository README fetched; `LICENSE` file fetched and confirmed **MIT License** | Verified. **Contradicts the master prompt's claim that no licence is declared** — an MIT licence file exists. The proposal states this accurately and does not treat MapleTrace as a peer-reviewed source |

## Important correction to the prompt

The master prompt (Part 4, 2.1.8) says MapleTrace "reportedly does not declare an open-source
licence". During verification, `LICENSE` was fetched from the repository and contains the MIT
License (Copyright (c) 2026 MapleTrace contributors). The proposal text and table were written to
reflect the verified fact: the repository includes an MIT licence notice, Forensiq is not a fork of
MapleTrace, and no code is reused. The prompt's instruction not to assume reuse is retained.

## Items that still require student or supervisor confirmation

1. IJRASET author order for `nor2023improving` (see flag above).
2. Page range for `ester1996density` (KDD-96, 226–231).
3. Volume/issue/pages for `shah2017protecting` (JDFSL 2017), if the template requires them.
4. Citation year/issue for `li2022survey` (early access 2020 vs print 2022).
5. Whether the supervisor accepts preprints (`gao2023retrieval`, `gorwade2026iidfif`) and a
   GitHub project (`mapletrace2026`) in the reference list.
6. Full-text re-reading of every cited paper is recommended before submission so that each
   sentence-level claim is confirmed against the original wording.
