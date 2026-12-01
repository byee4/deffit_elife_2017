# The C. elegans neural editome reveals an ADAR target mRNA required for proper chemotaxis

Analysis notebooks for:

> Deffit SN, Yee BA, Manning AC, Rajendren S, Vadlamani P, Wheeler EC, Domissy A, Washburn MC, Yeo GW, Hundley HA. *eLife* 2017;6:e28625. https://doi.org/10.7554/eLife.28625

## Contents

| Notebook | Description |
|---|---|
| `notebooks/hundley_rnae_20160210_final_analysis.ipynb` | Main analysis: WS254 annotation prep, editing-site annotation and filtering, region pie chart, comparison to known and Sanger-validated sites, differential expression checks, clec-41, Supplementary files 1-2. |
| `notebooks/reviewer_responses_minor_ws254.ipynb` | Reviewer response analyses: intronic editing sites and intron retention (junction counts). |

Editing sites were called with [SAILOR](https://github.com/yeolab/sailor). Annotations: WormBase WS254.

## Notes

- Notebooks were run with Python 2 on the UCSD TSCC cluster. Outputs have been cleared.
- File paths refer to the original cluster storage and must be changed to run elsewhere.

## License

See `LICENSE` (UC Regents, non-commercial academic use).
