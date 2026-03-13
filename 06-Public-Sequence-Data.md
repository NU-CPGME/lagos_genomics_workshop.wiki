**March, 2026**

*Egon A. Ozer, MD PhD (<e-ozer@northwestern.edu>)*  
*Ramon Lorenzo Redondo, PhD (<ramon.lorenzo@northwestern.edu>)*  
*Judd F. Hulquist, PhD (<judd.hultquist@northwestern.edu>)*
*Lacy M. Simons, MPH (<lacy.simons@northwestern.edu>)*

---

# NCBI Genbank and SRA

For genome or gene sequence information, use [NCBI Datasets](https://www.ncbi.nlm.nih.gov/datasets/docs/v2/command-line-tools/download-and-install/). Use a web browser to find sequence information on NCBI [Genomes](https://www.ncbi.nlm.nih.gov/home/genomes/), [Taxonomy](https://www.ncbi.nlm.nih.gov/taxonomy), or other databases. 

## Section 4.1 -  Genome download instructions (Genbank)

<a href="https://www.ncbi.nlm.nih.gov/datasets/genome/"><img src="images/ncbi-genomes.png"></a>

Activate the `ncbi_datasets_env` Conda environment (including the conda-forge package `ncbi-datasets-cli`):
```
micromamba activate ncbi_datasets_env
```

Download a single genome sequence with gene and protein sequences and annotations:
```
datasets download genome accession GCF_000006765.1 \
  --filename PAO1.zip \
  --include genome,cds,protein,gbff
```

Download all genome sequences for a species
```
datasets download genome taxon "Human respiratory syncytial virus" \
  --filename RSV.zip
```

## Section 4.2 - Sequence read download instructions (SRA)

Online instructions here: [https://www.ncbi.nlm.nih.gov/sra/docs/sradownload/](https://www.ncbi.nlm.nih.gov/sra/docs/sradownload/)

Use a web browser to search [SRA](https://www.ncbi.nlm.nih.gov/sra) for run IDs. 

As an example, we'll first search for all sequence reads of respiratory syncytial virus (RSV) type B send the results to the SRA Run Selector for further filtering: 

<a href="https://www.ncbi.nlm.nih.gov/sra"><img src="images/SRA_screenshot_1.png"></a>

In SRA Run Selector, we can further filter the reads to only include those that were sequenced on an Illumina platform from isolates from Switzerland:

<img src="images/SRA_screenshot_2.png">

The read accession numbers of the selected sequencing runs can be downloaded as a list. 

Activate the Conda environment (including the BioConda package `sra-tools`):

```
micromamba activate sratools_env
```

Get read files for one sequencing run:
```
prefetch SRR11192680
fasterq-dump SRR11192680
```

Get read sequences from a list of run IDs downloaded from SRA: 
```
prefetch --option-file /projects/e32825/data/SRR_Acc_List.txt
fasterq-dump SRR111*
```

---

# [Back to table of contents](Home)

---

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.