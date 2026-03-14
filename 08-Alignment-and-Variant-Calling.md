**March, 2026**

*Egon A. Ozer, MD PhD (<e-ozer@northwestern.edu>)*  
*Ramon Lorenzo Redondo, PhD (<ramon.lorenzo@northwestern.edu>)*  
*Judd F. Hulquist, PhD (<judd.hultquist@northwestern.edu>)*  
*Lacy M. Simons, MPH (<lacy.simons@northwestern.edu>)*  

---

<img src="images/alignment.png" width="400"/>  

>Figure 1: Reference-based alignment example. From: _McVicar, Nathaniel et al. ArXiv [abs/1805.00106](https://doi.org/10.48550/arXiv.1805.00106) (2018)_

In this section we're going to perform reference-based alignments. To save on time and computational resources, we are going to demonstrate this process using bacterial sequencing reads. The same general concepts apply to fungal genome alignments, but can also be more complex due to the presence of multiple chromosomes and variations in ploidy among some species. For today we'll keep it a bit more simple as an introduction. 

Alignments can be more sensitive to identifying single nucleotide variants and small insertions or deletions. This is especially the case if you have repeated sequences or mixed populations as might be the case in some infections. Also, if your reference is very similar to your sequenced isolate, alignment can allow for greater confidence in variant calls and direct comparisons. 

Now activate the assembly conda environment:

## Section 1 - Align reads to reference sequence

> [!IMPORTANT] 
> We will use the `alignment_env` micromamba environment for all steps in this section:
>```Shell
>micromamba activate alignment_env
>```

The first step of aligning sequencing reads to a reference genome sequence uses different software depending on whether you are using reads from an Oxford Nanopore sequencer (long) or an Illumina sequencer (short). In both cases, the result is an alignment file in the BAM format that can be used in the subsequent steps. 

### 1.1 Nanopore long reads

To align the *Candida auris* nanopore long reads we can use the program [minimap2](https://github.com/lh3/minimap2)

```Shell
minimap2 \
  -x lr:hq -a \
  reference/B11220.fasta \
  nanopore_reads/CA.fastq.gz > CA.sam
```

**Settings**
Setting | Description
--- | ---
`-a` | Output SAM-formatted file
`-x map-ont` | Preset for nanopore alignments

>[!NOTE]
>When aligning reads produced using R10.4.1 flowcells with high- or super-accuracy basecalling, you'll use the `lr:hq` setting. Newer nanopore flowcells and basecallers are much more accurate. For older, more error-prone nanopore reads generated using older R9.4.1 flowcells, use the `map-ont` setting instead. 

After aliging the reads to the reference and creating the SAM file we will use samtools to convert the SAM file to the binary BAM format, sort it, and index it.  

Convert from SAM to BAM:

```Shell
samtools view -Sb -F 4 CA.sam > CA.bam
```

Sort the BAM file by position:

```Shell
samtools sort -o CA_sorted.bam CA.bam
```

Indext the sorted BAM file:

```Shell
samtools index CA_sorted.bam
```

**Settings**
Setting | Description
--- | ---
`-Sb` | Use SAM format as input and output to BAM format
`-F 4` | Do not output any reads that did not align to the reference

### 1.2 Illumina paired-end short reads
 
Here we will align Illumina reads of a Group A Streptoccus (GAS) bacterium *Streptococcus pyogenes* against a reference genome of the same species using `bwa` instead of `minimap2`.

Again we will use samtools to convert and sort the output file, but this time we'll use the pipe feature `|` to perform all the steps (other than indexing) in one command. 

```Shell
bwa mem \
  reference/GAS_NGAS638.fasta \
  illumina_reads/GAS_1.fastq.gz \
  illumina_reads/GAS_2.fastq.gz | \
  samtools view -Sb -F 4 - | \
  samtools sort -o GAS.sorted.bam -

samtools index GAS.sorted.bam
```

## Section 2 - Call consensus with bcftools

We'll use [bcftools mpileup]() to generate a pileup of the GAS alignment and pipe that to [bcftools call](https://samtools.github.io/bcftools/bcftools.html#call) to generate a [VCF](https://samtools.github.io/hts-specs/VCFv4.2.pdf) file of single nucleotide variants 

```Shell
bcftools mpileup \
  -E -Q 25 -q 30 -m 2 -a DP,SP,AD,ADF,ADR --ns 3072 \
  -f reference/GAS_NGAS638.fasta -Ou GAS.sorted.bam | \
  bcftools call -m -V indels -Ov --ploidy 1 - \
  > GAS.vcf
```

`mpileup` options:

Option | Explanation
--- | ---
`-E` | Recalculate per-Base Alignment Quality (BAQ)
`-Q 25` | Skip bases with BAQ < 25
`-q 30` | Skip alignments with mapping quality < 30
`-m 2` | Minimum number gapped reads for indel candidates (default)
`-a` | Add additional information to the output (see VCF link above for more info)
`--ns 3072` | Skip any reads with SAM flag 3072, i.e. marked as duplicate or supplementary

`call` options:

Option | Explanation
--- | ---
`-m` | Multiallelic base caller 
`-V indels` | Skip indel sites (only output SNVs)
`-Ov` | Output uncompressed VCF-format file
`--ploidy 1` | Assume reference is haploid


## Section 3 - Generate consensus sequence

This [script](https://github.com/egonozer/bcftools_filter) uses the output of the VCF file to generate a consensus sequence based on the reference. 

```Shell
perl scripts/bcftools_filter.pl \
  -f reference/GAS_NGAS638.fasta \
  -h \
  -o GAS \
  GAS.vcf \
  > GAS.consensus.fasta \
  2> GAS.bcftools_filter_log.txt
```

## Section 4 - Alternative approach #1: Snippy

[Snippy](https://github.com/tseemann/snippy) is a nice "all-in-one" pipeline for generating alignments and using those alignments to determine variants. If you supply a genbank file as the reference sequence, the program will also annnotate the variants, i.e. call synonymous, non-synonymous, or frameshift. This works well for single alignments and annotating variants, but is a little harder to work with for phylogenetic analyses of multiple sequences (YMMV).

```Shell
snippy \
	--outdir GAS_snippy \
	--reference reference/GAS_NGAS638.gbk \
	--R1 illumina_reads/GAS_1.fastq.gz \
	--R2 illumina_reads/GAS_2.fastq.gz \
	--cpus 4
```

**Settings**

Setting | Description
--- | ---
`--outdir` | Name of the directory the output files will go into. You'll get an error if this directory already exists
`--reference` | Genome sequence to use as an alignment reference. Can be fasta or genbank file.
`--R1` & `--R2` | Paired-end read files
`--cpus` | Number of compute cores to use.

For more detail on settings, visit <https://github.com/tseemann/snippy> or run `snippy --help`

**Outputs**

_Adapted from <https://github.com/tseemann/snippy>. Follow the link to see the full list of output files._

Extension | Description
----------|--------------
.tab | A simple [tab-separated](http://en.wikipedia.org/wiki/Tab-separated_values) summary of all the variants
.html | A [HTML](http://en.wikipedia.org/wiki/HTML) version of the .tab file for viewing in a web browser like Chrome or Safari
.bam | The alignments in [BAM](http://en.wikipedia.org/wiki/SAMtools) format. Includes unmapped, multimapping reads. Excludes duplicates.
.bam.bai | Index for the .bam file
.aligned.fa | A version of the reference but with `-` at position with `depth=0` and `N` for `0 < depth < --mincov` (**Note: snippy manual says this file "does not have variants," but in the current version 4.6.0 it does incorporate the single nucleotide variants**)
.consensus.fa | A version of the reference genome with *all* variants instantiated (substitutions and indels), but no masking of positions under minimum depth
.consensus.subs.fa | A version of the reference genome with *only substitution* variants instantiated, but no masking of positions under minimum depth
.log | A log file with the commands run and their outputs

To view the Snippy html output, you can download it from the GitHub site here: [snippy output](https://github.com/NU-CPGME/ims_workshop_2025/tree/main/example_output/snippy)


## Section 5 - Alternative approach #2: Breseq

[Breseq](https://barricklab.org/twiki/bin/view/Lab/ToolsBacterialGenomeResequencing) is another program that aligns reads to a reference genome sequence, identifies variants, and annotates them. The program was designed to compare very closely-related isolates from evolution experiments, but is still useful for identifying mutations.

```Shell
breseq \
  -r reference/GAS_NGAS638.gbk \
  -j 4 \
  --brief-html-output \
  -o breseq \
  illumina_reads/GAS_1.fastq.gz illumina_reads/GAS_2.fastq.gz
```

Setting | Description
--- | ---
`-r` | Genome sequence to use as an alignment reference. Can be fasta or genbank file.
`-j` | Number of compute cores to use.
`-o` | Name of the directory the output files will go into.
`--brief-html-output` | produces less detailed results, but runs much faster

Results are located at `breseq/output/index.html` folder and can be viewed in a web browser (i.e. Firefox). 

```Shell
firefox breseq/output/index.html 
```

---

# [Back to table of contents](Home)

---

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.