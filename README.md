# The C. elegans neural editome reveals an ADAR target mRNA required for proper chemotaxis

Analysis notebooks for:

> Deffit SN, Yee BA, Manning AC, Rajendren S, Vadlamani P, Wheeler EC, Domissy A, Washburn MC, Yeo GW, Hundley HA. *eLife* 2017;6:e28625. https://doi.org/10.7554/eLife.28625

## Contents

| Notebook | Description |
|---|---|
| `notebooks/hundley_rnae_20160210_final_analysis.ipynb` | Main analysis: WS254 annotation prep, editing-site annotation and filtering, region pie chart, comparison to known and Sanger-validated sites, differential expression checks, clec-41, Supplementary files 1-2. |
| `notebooks/reviewer_responses_minor_ws254.ipynb` | Reviewer response analyses: intronic editing sites and intron retention (junction counts). |

Editing sites were called with [SAILOR](https://github.com/yeolab/sailor). Annotations: WormBase WS254.

## Running

```
conda env create -f environment.yml
conda activate deffit_elife_2017_py27
jupyter nbconvert --to notebook --execute --ExecutePreprocessor.kernel_name=python2 notebooks/hundley_rnae_20160210_final_analysis.ipynb
jupyter nbconvert --to notebook --execute --ExecutePreprocessor.kernel_name=python2 notebooks/reviewer_responses_minor_ws254.ipynb
```

The same environment is available as a container, `ghcr.io/yeolab/deffit_elife_2017:1.0.0` ([Dockerfile](https://github.com/YeoLab/containers/tree/main/images/deffit_elife_2017/1.0.0)).

Run the main notebook first; the reviewer notebook reads its outputs. The main notebook loads the full WS254 GFF3 (4.7 GB) and needs about 128 GB of memory.

Inputs (paths are set at the top of each notebook):

- WormBase WS254 `c_elegans.PRJNA13758.WS254.annotations.gff3` (from the WormBase FTP).
- SAILOR editing calls (`*.ranked.conf`), DESeq2 output (`diffexp.tsv`), STAR splice junction tables, BAMs, and the lists of known edited genes, ADR-1 RIP targets, Sanger-validated sites and GO associations. These are not included.
- `bedtools` 2.26.0 (development build 2017-04-04, for a `closest` bug fix) at the path in `BEDTOOLS`.
- [junction-counter](https://github.com/byee4/junction-counter) for the reviewer notebook.

## Reproducibility

Both notebooks were re-run in 2026 with `environment.yml`. The results match the 2017 outputs:

- 7,362 editing sites (the 2017 output also has 7,362; the paper reports 7,361), with the same region, gene and edit fraction for every site. Some sites list a different transcript isoform of the same gene, because the region sort is not stable.
- Supplementary file 1 tables: the same rows.
- Supplementary file 2: the same 76 upregulated and 93 downregulated genes; values agree to within 1e-7.
- Reviewer response intron tables differ slightly (438 vs 441 edited introns; small junction count differences) because of the isoform tie-breaking above and the current junction-counter code.

Three files in the original 2017 output folder (`analysis/editor_response_minor_1/ws254`) are not written by either notebook, and the code that made them has not been found yet:

- `filtered.bed`
- `filtered.bed.annotated`
- `unscored_editing_candidates.bed`

## Notes

- Python 2.7 on the UCSD TSCC cluster. Outputs have been cleared.
- File paths refer to TSCC storage and must be changed to run elsewhere.

## License

See `LICENSE` (UC Regents, non-commercial academic use).
