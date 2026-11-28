# RAAK cartilage expression reproducibility

This archive documents a donor-omission analysis of 33 paired cartilage samples from within-joint affected and macroscopically preserved regions in the RAAK study. The supplementary Dunn analysis compares two sampled regions within the same knee.

## Versioned files

- [Reproducibility archive, v1.0.0](https://github.com/1209433622cz-maker/raak-cartilage-reproducibility/releases/download/v1.0.0/ARP_Reproducibility_Archive.zip)
- [SHA-256 checksum](https://github.com/1209433622cz-maker/raak-cartilage-reproducibility/releases/download/v1.0.0/SHA256SUMS.txt)

The ZIP includes the specimen-to-accession maps, derived contrasts, omission summaries, analysis scripts, editable vector panels, and figure input tables. Its README gives commands for checking the results, recalculating the contrasts from the public sources, and rendering the figures.

## Verify and reproduce

Check the ZIP against the SHA-256 in [SHA256SUMS.txt](SHA256SUMS.txt). Extract the archive and, from the extracted directory, run:

```sh
python analysis/verify_outputs.py
```

The verifier checks the archive's payload hashes and recomputes the manuscript comparison totals from the saved tables. The package documents software versions and pins external files in `Source_Objects.tsv`.

## Source studies

- RAAK expression data [GSE57218](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE57218) and [associated paper](https://doi.org/10.1371/journal.pone.0103056).
- Dunn RNA-seq series [E-MTAB-4304](https://www.ebi.ac.uk/biostudies/arrayexpress/studies/E-MTAB-4304), read archive [ERP013914](https://www.ebi.ac.uk/ena/browser/view/ERP013914), and [associated paper](https://doi.org/10.1016/j.joca.2016.03.007).

Cite the public source studies and identify the archive version used for reproduction. Reuse of the source data follows the original repository terms.
