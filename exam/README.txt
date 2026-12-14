================================================================================
CSCS 2302 – Smart System Design and Analysis (Fall 2026)
Final Examination — Supplementary Research Materials (README & Data Dictionary)
================================================================================

Project Title:
  Smart Traffic Lights That Learn: A Systematic Literature Review of
  Reinforcement Learning for Traffic Signal Control — From Simulation to
  Real Streets (2019–2026)

Group Members & Contributions:
  - Rakhimzhanov Amangeldy (R1): Protocol design & lock (v1.0), Scopus & IEEE
    Xplore search execution, title/abstract & full-text screening, RQ1–RQ2
    methodological taxonomy.
  - Nurkin Aidar (R2): Web of Science CC search execution, independent
    screening & Cohen's kappa calibration, QA1–QA5 scoring, Validation Realism
    Level (VRL 0–5) coding, RQ3 & RQ5 deployment barrier analysis.
  - Sultan Sakyp (R3): Reproducible Python SLR pipeline (slr/), PRISMA 2020
    automation, Master Evidence Register workbook, quantitative RI (%)
    synthesis (RQ4), research-gap ledger & deployment roadmap (RQ6).

Study Type:
  Systematic Literature Review (PRISMA 2020), Frozen Corpus v1.0
  Search Date: 04 December 2026 (Wave 1 across Scopus, Web of Science CC, IEEE)
  Corpus Size: 2,494 raw -> 1,977 unique -> 1,928 screened -> 225 included
               reports (224 independent study families).

================================================================================
1. DIRECTORY STRUCTURE & FILE INDEX
================================================================================

01_Data_and_Worksheets/
  Master_Evidence_Register.xlsx   15-sheet master workbook integrating search
                                  log, deduplication, screening, QA1–QA5,
                                  45-field technical extraction, quantitative
                                  comparisons, RQ evidence, and gap ledger.
  protocol/
    search_log.csv                Complete database query log (S1–S3, dates,
                                  filters, record counts, Scopus preview note).
    search_strings.json           Exact locked search strings for Scopus, WoS,
                                  and IEEE Xplore.
    amendments.csv                Protocol Amendment A1 (full-text retrieval
                                  prioritization preserving 100% VRL 3–5 recall).
    codebook.csv                  45-field extraction codebook with variable
                                  definitions, allowed values, and units.
    known_relevant_papers.csv     20-paper gold-standard pilot validation set
                                  (19/20 = 95.0% recall).
    method_families.csv           Conceptual taxonomy of the 9 RL families.
    submission_audit_template.csv PRISMA 2020 & submission completeness audit.
    reference_audit_template.csv  Verified DOI/metadata audit for core citations.
  screening/
    title_abstract.csv            1,928 screened records with R1/R2 decisions.
    full_text.csv                 1,555 full-text records (227 assessed, 2 E3,
                                  1,328 E9 logged under Amendment A1).
    included_studies.csv          Final 225 included reports (P001–P225).
  quality/
    quality_assessment.csv        QA1–QA5 scores (0–10 pts) for all 225 reports
                                  (17 High, 208 Moderate, 0 Limited).
  extraction/
    technical_extraction.csv      45-field technical & VRL 0–5 extraction table.
    quantitative_extraction.csv   19 primary quantitative comparisons (RI %).
  synthesis/
    rq_evidence.csv               Structured RQ1–RQ6 evidence summary.
    research_gaps.csv             Prioritized research-gap ledger (G01–G05).

02_Code_Models_or_Method/
  slr/                            Python package implementing ingest, dedup,
                                  screening, QA, extraction, PRISMA, synthesis,
                                  and Excel workbook generation.
  scripts/                        Deterministic enrichment & report builders.
  tests/                          Unit and end-to-end pipeline tests (synthetic
                                  fixtures only; never mixed with real corpus).
  docs/                           Planning, protocol v1.0, and methodology docs.
  requirements.txt                Exact Python dependencies.

03_Results_and_Figures/
  prisma/
    prisma_flow.png               PRISMA 2020 flow diagram (computed from data).
    prisma_counts.csv             Exact PRISMA counts at every screening stage.
  synthesis/
    synthesis_report.md           Full compiled synthesis report (Steps 22–27).
    taxonomy.md                   RL-TSC taxonomy with counts & Mermaid map.
    tables/*.csv                  All 30 computed synthesis tables (RQ1–RQ6,
                                  method comparison, RI%, meta-analysis check,
                                  dataset reuse, gap matrix).
    figures/*.png                 All 9 200-dpi analytical figures.

================================================================================
2. SOFTWARE VERSIONS & REPRODUCIBILITY INSTRUCTIONS
================================================================================

Tested Environment:
  Python 3.12 | pandas >= 2.0 | openpyxl >= 3.1 | matplotlib >= 3.7 |
  numpy >= 1.24 | pytest >= 7.0

To reproduce all PRISMA counts, figures, tables, and the Master Workbook from
the full repository root:
  1. pip install -r requirements.txt
  2. python -m pytest -q
  3. python -m slr prisma
  4. python -m slr synthesis
  5. python -m slr workbook

Zero counts or metrics are estimated or invented; every figure and table is
computed deterministically from the CSV files in 01_Data_and_Worksheets/.

================================================================================
3. MAPPING OF FILES TO PAPER & PRESENTATION RESULTS
================================================================================

  PRISMA 2020 flow & counts      -> 03_Results_and_Figures/prisma/prisma_flow.png
                                    03_Results_and_Figures/prisma/prisma_counts.csv
  RQ1 Landscape (years/venues)   -> 03_Results_and_Figures/synthesis/tables/papers_per_year.csv
                                    03_Results_and_Figures/synthesis/figures/fig_papers_per_year.png
  RQ2 RL Formulations & Taxonomy -> 03_Results_and_Figures/synthesis/tables/method_family_comparison.csv
                                    03_Results_and_Figures/synthesis/figures/fig_rl_family_by_year.png
  RQ3 Validation Realism (VRL)   -> 03_Results_and_Figures/synthesis/tables/vrl.csv
                                    03_Results_and_Figures/synthesis/figures/fig_vrl_distribution.png
                                    03_Results_and_Figures/synthesis/figures/fig_heatmap_family_vrl.png
  RQ4 Quantitative Performance   -> 03_Results_and_Figures/synthesis/tables/ri_by_metric_baseline_family.csv
                                    03_Results_and_Figures/synthesis/tables/meta_analysis_feasibility.csv
                                    03_Results_and_Figures/synthesis/figures/fig_ri_by_baseline.png
  RQ5 Deployment Barriers        -> 03_Results_and_Figures/synthesis/tables/barriers.csv
                                    03_Results_and_Figures/synthesis/figures/fig_barriers.png
  RQ6 Research Gaps              -> 01_Data_and_Worksheets/synthesis/research_gaps.csv
                                    03_Results_and_Figures/synthesis/tables/gap_matrix.csv

================================================================================
4. ATTRIBUTION & DATA PROVENANCE
================================================================================

All database records were exported from institutional KBTU subscriptions to
Web of Science Core Collection, IEEE Xplore, and Scopus (04 Dec 2026). Shared
group screening, QA, and extraction worksheets are clearly attributed to R1,
R2, and R3 in each CSV file. No private data, credentials, or licensed full-text
PDFs are included in this archive.
