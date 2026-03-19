**March, 2026**

*Egon A. Ozer, MD PhD (<e-ozer@northwestern.edu>)*  
*Ramon Lorenzo Redondo, PhD (<ramon.lorenzo@northwestern.edu>)*  
*Judd F. Hulquist, PhD (<judd.hultquist@northwestern.edu>)*  
*Lacy M. Simons, MPH (<lacy.simons@northwestern.edu>)*  

---

# Long read sequence assembly

Long read sequencing technologies have provided the promise for better resolution and more complete assembly of microbial genomes. Long reads have the potential to bridge repetitive regions in the genome and resolve ambiguities in genome organization that short reads might miss. 

There are several programs available for creating assemblies from long reads. These include, but are not limited to:

* [Flye](https://github.com/mikolmogorov/Flye)
* [Raven](https://github.com/lbcb-sci/raven)
* [miniasm](https://github.com/lh3/miniasm) + [racon](https://github.com/isovic/racon)
* [Canu](https://github.com/marbl/canu)
* [NextDenovo](https://github.com/Nextomics/NextDenovo)
* [Redbean](https://github.com/ruanjue/wtdbg2)

These each have their pros and cons which are outside of the scope of this workshop to discuss here. Suffice it to say Flye and Raven are perhaps the most often used for microbial genome assemblies.

For these exercises we will assemble and analyze the genome of a nanopore-sequenced *Candidozyma auris* isolate [SI-CAU-1199](https://www.ncbi.nlm.nih.gov/sra/SRR32957671) previously downloaded from NCBI SRA. These reads were sequenced on an Oxford Nanopore PromethION P2 Solo and basecalling was performed using the SUP (super accuracy) model in Guppy.

> [!NOTE]
> [Filtlong](https://github.com/rrwick/Filtlong) was used to downsample the reads to about 40x for this workshop.

## Section 1 - Assess nanopore read quality

> [!IMPORTANT] 
> We will use the `assembly_env` micromamba environment for all steps in this section:
>```Shell
>micromamba activate assembly_env
>```

First we will use the [NanoPlot](https://github.com/wdecoster/NanoPlot) program to check the characteristics of the nanopore reads:

```Shell
NanoPlot -t 4 -o nanoplot --fastq nanopore_reads/CA.fastq.gz
```

Open the `NanoPlot-report.html` file in the Firefox web browser:

```Shell
firefox nanoplot/NanoPlot-report.html
```

<img src="images/nanoplot.png">


## Section 2 - Generate a *de novo* assembly


We'll use Raven for our assembly as it is fast and simple.  

> [!CAUTION]
> This section will only work on Intel-based computers. The Raven conda package for ARM / Silicon processor systems is non-functional; use Flye for assembly instead. 

```Shell
raven \
    -t 4 \
    -F CA.raven.gfa \
    nanopore_reads/CA.fastq.gz \
    > CA.raven.fasta
```

`-t`: Number of threads

`-F`: Name of the GFA file to output in addition to the assembly. This is an optional step that will produce a graphical fragment assembly (GFA) file for assembly visualization using Bandage. 

**Output**

Raven adds some information about the assembly to the header lines of the output fasta file. To output just the header lines to the terminal, you can use the grep command to output lines that have the `>` character:

```
grep ">" CA.raven.fasta
```

Output of above command:

> [!NOTE]
> Raven's algorithm is non-deterministic so your output may look a bit different than this.

```
>Utg2878 LN:i:28227 RC:i:7 XO:i:1
>Utg2880 LN:i:4171560 RC:i:484 XO:i:0
>Utg2882 LN:i:1003033 RC:i:116 XO:i:0
>Utg2884 LN:i:1440132 RC:i:144 XO:i:0
>Utg2886 LN:i:1001716 RC:i:120 XO:i:0
>Utg2888 LN:i:1729775 RC:i:206 XO:i:0
>Utg2890 LN:i:779640 RC:i:91 XO:i:0
>Utg2892 LN:i:2312521 RC:i:262 XO:i:0
```

Header field  |  Interpretation
--- | ---
`LN:i` | Length of the assembled sequence
`RC:i` | Number of reads that were used in the polishing step
`XO:i` | Was the sequence circularized? 0 = No, 1 = Yes

> #### Alternative
> If you have trouble assembling with raven, you can use the Flye assembler instead.
> ```Shell
> flye --nano-hq nanopore_reads/CA.fastq.gz -g 12m -t 4 -o flye
> ```

We can view the `CA.raven.gfa` in [Bandage](https://rrwick.github.io/Bandage/), a program for visualizing sequence assembly graphs. 

```Shell
Bandage
```

Select 'Load graph' in the menu to load the CA.raven.gfa file, then click the 'Draw graph' button.

In my case, this shows seven linear sequences and one circularized sequence. There was an ambiguous region (in purple) that was assigned to two of the chromosome sequences probably representing a repetitive sequence in the genome. You can select the 'Length' and 'Depth' buttons to show the lengths of each of the sequences as well as the coverage depths. 

<img src="images/bandage_ca.png" width="100%">

## Section 3 - Assembly characteristics

Assembly quality assement includes, but is not limited to, determination of the total number of contigs or scaffolds, the total length of the sequence, and the GC content. 

* Low numbers of contigs usually indicate a pretty good assembly where many unambiguous connections could be made. High numbers of contigs may indicate low read coverage or possible genome or read contamination from another source (though not always)
* Total contig length (sum of the lengths of all contigs) should be compared to the expected genome size of the species or organism. [NCBI Genome](https://www.ncbi.nlm.nih.gov/genome/) is a good source of expected genome sizes. 
* Percent GC content (i.e. the percentage of the sequence that is either cytosine or guanine bases) should also be compared to the expected genome GC content. 
* N50 is length of the contig such that contigs that length or longer account for >= 50% of the total assembly size. A small N50 value may indicate a more fragmented assembly.

_Commands_

```Shell
quast CA.raven.fasta \
  -r reference/B11220.fasta \
  -t 4 \
  --fungus
```

_Settings_

_Settings Used_

Setting | Descripton
--- | ---
`CA.raven.fasta` | Path to the input assembly file
`-r` |  Reference genome sequence file (OPTIONAL, see * below)
`-t` | Number of parallel threads to use
`--fungus` | Input is a fungal genome

\* Using a reference genome for comparision with the `-r` setting is optional, but can be used to determine possible misassemblies. Just be warned that if your reference genome sequence is not very closely related, you may end up with a number of false-positive missassembly warnings. _Caveat emptor_. 

_Outputs_

By default, outputs will be put into a directory called "quast_results". Here are a few of the output files worth noting:

Files | Description
--- | ---
`report.html` | A report file that can be opened in a web browser like Chrome or Safari.
`report.pdf` | A pdf version of the assembly report
`report.tsv` | A tab-separated version of the report table that can be viewed in a spreadsheet program like Excel or in a text editor


## Step 4 - Species identification

Next you should determine the species of the assembled genome. This can help determine whether the assembly was contaminated with multiple isolates or there was a mistake made in identifying the species biochemically. 

There are several software tools desinged to perform genus or species identification from sequences. These include [Kraken2](https://github.com/DerrickWood/kraken2), [BUSCO](https://busco.ezlab.org/), or [GAMBIT](https://theiagen.notion.site/GAMBIT-7c1376b861d0486abfbc316480046bdc#3f6610c81fbb4812b745234441514e12). All of these programs require large databases and can be very slow so we will not be using any of them in this workshop.

Instead we will use a small program, [Barrnap](https://github.com/tseemann/barrnap), to identify the 18S rRNA sequences in our assembly and then using the online BLAST database to determine the species of our genome.  

```Shell
barrnap \
    --kingdom euk \
    --outseq CA.barrnap.fasta \
    CA.raven.fasta
```

Setting | Description
--- | ---
`--kingdom` | Set to 'euk' to identify eukaryotic rRNA gene sequences
`--outseq` | Name of the file to which the rRNA gene sequences will be output

Next, print the sequence results to the screen:

```Shell
cat CA.barrnap.fasta
```

As there are several copies of rRNA genes in the genome, there will be many sequences in this file. Select one of the sequences starting with ">18S" and copy it.

Open Firefox and navigate to the NCBI Blast page: <a href="https://blast.ncbi.nlm.nih.gov/Blast.cgi" target="_blank">https://blast.ncbi.nlm.nih.gov/Blast.cgi</a>

Click "Nucleotide BLAST".

Under the "Choose Search Set" section, click the "rRNA/ITS database" button and select "18S ribosomal RNA sequences" from the dropdown menu:

<img src="images/blast_rna.png" width="100%">

Paste your 18S sequence in the Query Sequence box and push the BLAST button:

<img src="images/blast_rna_results.png" width="100%">

## Step 5 - Resistance gene identification

Antimicrobial resistance genes and mutations can be identified from genome assemblies. These can be used to track transmissions of resistance detemrinants or identify the emergence of resistant organisms in a region or population.

Databases and software for identification of resistance determinants in bacterial genomes include [AMRFinderPlus](https://www.ncbi.nlm.nih.gov/pathogens/antimicrobial-resistance/AMRFinder/) and the Comprehensive Antibiotic Resistance Database [CARD](https://card.mcmaster.ca/) (using the [RGI program](https://card.mcmaster.ca/analyze)).

For fungal genomes, there is the [FungAMR](https://card.mcmaster.ca/fungamrhome) database. To screen a fungal genome sequence for AMR resistance mutations from the FungAMR database we can use the [ChroQueTas](https://github.com/nmquijada/ChroQueTas) software. 

To list the fungal species included in the database, you can use the following commmand:

```Shell
ChroQueTas.sh --list_species
```

To identify resistance mutations in our *Candida auris* genome assembly:

```Shell
ChroQueTas.sh \
    -g CA.raven.fasta \
    -s Candidozyma_auris \
    -o chroquetas
```

Setting | Description
--- | ---
`-g` | Genome assembly file
`-s` | Species of the organism. Must match one of the species in the database
`-o` | Name of the output directory (will be created by the program)

The results will be found in the `chroquetas` directory in the `CA.raven.ChroQueTaS.AMR_summary.txt` file. This is a table of resistance-associated proteins, identified mutations, and evidence of resistance to antifungals / fungicides. 

In the Fungicide_resistancce column, the numbers in parentheses are the confidence scores with the first number being the highest positive confidence score and the second number being the lowest negative confidence score. Positive confidence scores belong to mutations that confer resistance and negative confidence scores are mutations reported in susceptible strains. Lower confidence scores indicate stronger evidence the mutation confers resistance (positive) or susceptibility (negative).

For example, if a mutation shows the result **Fluconazole(2/-8)** that means that for the antifungal drug fluconazole, there is a very strong mutational evidence that the mutation confers resistance to the drug (**2**) but that mutation has also been found in some susceptible strains (**-8**). For more detail about what level of evidence the confidence scores represent, see [this guide](https://github.com/nmquijada/ChroQueTas/wiki/Confidence-score-for-antimicrobial-resistance)

---

# Advanced Assemblies

These are approaches to genome assembly that could be used to improve the quality of the genome assemblies, but require more time and computational resources than we have available for this workshop. 

## Assembly polishing

It can be good practice to perform at least one round of polishing on an assembly regardless of which program was used to generate the assembly. This compares the assembly to the sequencing reads and corrects any assembly errors found. Oxford Nanopore provides a polishing program that is tuned to their read data called [Medaka](https://github.com/nanoporetech/medaka). This program compares reads to the assembly and generates a consensus sequence.

> [!NOTE]
> We will likely not run this step in the workshop as it can take a long time, but here are the commands in case you want to try on your own later. 

```Shell
micromamba activate medaka_env
unset PYTHONPATH

medaka_consensus \
    -i nanopore_reads/CA.fastq.gz \
    -d CA.raven.fasta \
    -o CA_medaka \
    -t 4 \
    -f

micromamba deactivate
```

Setting | Description
--- | ---
`-i` | Read sequence file
`-d` | Assembly file
`-o` | Directory where the output will be generated
`-t` | Number of threads
`-f` | Force overwrite of outputs


## Autocycler

Because there can be so much variation betweeen the outputs of the differnt assembler programs, combining the outputs from more than one program can often yield more accurate assembly results. [Autocycler](https://github.com/rrwick/Autocycler) is a newer pipeline that performs several steps to reconcile results from multiple assemblers (i.e. Raven + Flye + miniasm etc.). It performs the [following steps](https://github.com/rrwick/Autocycler/wiki/Illustrated-pipeline-overview):

1. Separates the reads into multiple overlapping subsamples
2. Generate assemblies from each of the subsampled read sets using multiple assemblers
3. Combine the assembly results
4. Cluster results from the assemblers to identify separate sequnces shared by the assemblies
5. Trim excess sequence from the clusters
6. Resolve and combine the sequences in each cluster to produce consensus sequences 

This can be a very hands-on, step-by-step process requiring careful monitoring and curation at each step to make sure the results are accurate and make sense. 

> [!CAUTION]
> Each step of the process requires manual validation, so before you use autocycler you should be very familiar with all of the steps performed by the program, potential pitfallls, and how to resolve them. The [Autocycler guide](https://github.com/rrwick/Autocycler/wiki) is the best place to learn more about these steps.   

<a href="https://github.com/rrwick/Autocycler/wiki/Illustrated-pipeline-overview" target="blank"><img src="https://github.com/rrwick/Autocycler/wiki/images/autocycler_overview.png" width="80%"></a>


---

# [Back to table of contents](Home)

---

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.