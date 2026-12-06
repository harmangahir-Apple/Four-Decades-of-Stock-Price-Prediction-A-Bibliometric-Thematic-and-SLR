# ARCO Revision-I — archival reproducibility materials

Companion to *Four Decades of Stock Price Prediction: A Bibliometric, Thematic, and Systematic Review of Computational Intelligence Approaches*.

## Published releases

- **Revised release (v3.0.0):** [10.5281/zenodo.24886937](https://doi.org/10.5281/zenodo.24886937). Public verification on 6 December 2026 matched all 24 filenames, sizes and MD5 checksums to the approved local payload. The additional archive was downloaded and its SHA-256 matched.
- **Historical release (v2.0.0):** [10.5281/zenodo.24773878](https://doi.org/10.5281/zenodo.24773878). All 23 historical files were preserved and verified unchanged.
- **All versions (concept DOI):** [10.5281/zenodo.24497075](https://doi.org/10.5281/zenodo.24497075).
- **Recorded search expressions:** [ARCO_Recorded_Search_Queries_2026-11-25.md](ARCO_Recorded_Search_Queries_2026-11-25.md).

The cumulative v3.0.0 release preserves the historical workbook, tables and scripts. Use `ARCO_RevisionI_v3_Additional_Reproducibility.zip` for revised results rather than the historical N=353 tables and scripts. Its SHA-256 is:

```
8e295da040229e1ab322c609699ba837970c29526903b8938789f7b2ac08e296
```

## Reproduction

Extract the additional archive into a fresh directory, install the dependencies specified in `revised_analyses/requirements.txt`, and execute from the extracted root:

```bash
sha256sum -c SHA256SUMS.txt
python revised_analyses/code/reproduce.py --output-dir replay_A_C_D_E --figures --dpi 600
python module_B/code/reproduce_module_B.py --output-dir replay_B
```

The additional archive contains derived data, scripts, reference results, figures, data dictionaries, protocols and reproduction instructions. It supports reproduction of the four-state audit (4,750 positions; 475 candidates), ICA–RCA repeatability (1,386 paired positions; 99 studies), held-out classification comparison (120 records; eligible frame 4,814), validation/preprocessing reconciliation, multi-axis component synthesis and targeted reporting assessments. The paired classification analysis uses frozen predictions. Raw-text classifier replay, independent human-coder validation, exhaustive source extraction and complete end-to-end bibliometric replication are outside the public bundle's scope. Figure bytes may vary by rendering environment.

## Licensing and historical scope

Historical files retain their original license scope. The author-approved new original Python software is MIT licensed; rights-cleared new derived datasets, results, figures and documentation are CC BY 4.0, as specified in `LICENSE_SCOPE_V3.md` within the additional archive. No restricted bibliographic exports, original source PDFs or private adjudication narratives are included in the additional archive. The historical `SHA256SUMS.txt` covers historical files only; the additional archive has its own manifest. Candidate-status wording within frozen materials records their preparation history and does not indicate the current publication status. Cite the published version-specific DOI above.
