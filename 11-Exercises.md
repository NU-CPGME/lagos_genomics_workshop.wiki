**March, 2026**

*Egon A. Ozer, MD PhD (<e-ozer@northwestern.edu>)*  
*Ramon Lorenzo Redondo, PhD (<ramon.lorenzo@northwestern.edu>)*  
*Judd F. Hulquist, PhD (<judd.hultquist@northwestern.edu>)*  
*Lacy M. Simons, MPH (<lacy.simons@northwestern.edu>)*  

---

# Sequence Data Exercise

### Nanopore sequencing run

During the workshop this week you learned how to isolate genomic DNA, prepare sequencing libraries, and load and run the MinION sequencer. 

Here are some summaries of the sequencing run taken from the MinION about **5 hours** into the run:

**Sequence output over time**

<img src="images/kp_np_output.jpeg" width="80%" style="display: block; margin: 0 auto">

**Amount of sequence by read length**

<img src="images/kp_np_reads.jpeg" width="80%" style="display: block; margin: 0 auto">

**Read qualty scores**

<img src="images/kp_np_quality.jpeg" width="80%" style="display: block; margin: 0 auto">

**Barcode distributions**

<img src="images/kp_np_barcodes.jpeg" width="80%" style="display: block; margin: 0 auto">

### Exercises

Using the sequencing reads of one of the four isolates with the highest number of reads (barcode 04), please run the following analyses:


#### 1. In Terminal, create a new directory in your home directory named `exercise`. 

<summary><i>Hint: </i></summary>
<details>

>Use the `mkdir` command to create `~/exercise`
>

</details>

<br>

#### 2. Copy the sequence read file `KP.fastq.gz` from one of the USB drives into the `exercise` folder

i. Devices > USB > General UDisk  
ii. In the popup click "Cancel"  
iii. In the terminal paste:  
```Shell
rsync -aP /media/pathogen/WORKSHOP/KP.fastq.gz /home/pathogen/exercise/
```
iv. Eject the disk after the transfer finishes  

<br>

#### 3. In Terminal, change directory into the `exercise` directory

<summary><i>Hint: </i></summary>
<details>

>Use the `cd` command to move into the `~/exercise` directory
>

</details>

<br>

#### 4. Download the *Klebsiella pneumoniae* reference genome sequence of strain HS11286, accession number `GCF_000240185.1`, from NCBI using the `datasets` command. 

* Activate the `ncbi_datasets_env` environment!
* Download the genome sequence file and Genbank annotated sequence file using the `--include genome` option
* Save the zipped directory as `KPref.zip`
* Decompress the downloaded zip file with the `unzip` command

<br>

#### 5. Use `NanoPlot` to check the sequence read set. 

* Activate the `assembly_env` environment!

<summary><i>Hint: </i></summary>
<details>

> See <a href="https://github.com/NU-CPGME/lagos_genomics_workshop/wiki/07-Long-Read-Assembly#section-1---assess-nanopore-read-quality" target="_blank">this section</a> on the **Long Read Assembly** page for the commands. Remember to change the path to the read file from `nanopore_reads/CA.fastq.gz` to `KP.fastq.gz`
>

</details>   

<br>

**Questions:**
* What is the mean read length?
* How many reads are there? 
* What is the total number of bases in the reads? 
* If the approximate genome size of the organism is 5.5 million bases, what is the average read coverage of the genome based on these results?

<br>

#### 6. Assemble filtered read sequences using `raven`, but remove the `--fungus` option from the command.

<summary><i>Hint: </i></summary>
<details>

> See <a href="https://github.com/NU-CPGME/lagos_genomics_workshop/wiki/07-Long-Read-Assembly#section-2---generate-a-de-novo-assembly" target="_blank">this section</a> on the **Long Read Assembly** page for the commands. Remember to change the path to the read file from `nanopore_reads/CA.fastq.gz` to `KP.fastq.gz`. You can change the output file names, too, if you would like.
>

</details> 

<br>

**Questions:**  
* How many total sequences are in the assembly? 
* How many sequences are circular vs linear?

<br>

#### 7. View the assembly gfa file in `Bandage`. 

<br>

#### 8. Check assembly quality using `quast` relative to the reference genome sequence you downloaded in step 4 above found in the `ncbi_dataset/data/GCF_000240185.1` directory.

<summary><i>Hint: </i></summary>
<details>

> See <a href="https://github.com/NU-CPGME/lagos_genomics_workshop/wiki/07-Long-Read-Assembly#section-3---assembly-characteristics" target="_blank">this section</a> on the **Long Read Assembly** page for the commands. Remember to change the path to the assembly sequence file you just generated.
>

</details>

<br>

**Questions:**
* What is the total genome size? 
* What is the average percent GC content?

<br>

#### 9. **BONUS**: Find the 16S rRNA gene sequence using `barrnap` and identify the species using the BLAST 16S ribosomal RNA database

* Use `--kingdom bac` instead of `--kingdom euk` in the command

<summary><i>Hint: </i></summary>
<details>

> See <a href="https://github.com/NU-CPGME/lagos_genomics_workshop/wiki/07-Long-Read-Assembly#step-4---species-identification" target="_blank">this section</a> on the **Long Read Assembly** page for the commands. On the BLAST page, select the "16S ribosomal RNA sequences" database. 
>

</details>

---

# [Back to table of contents](Home)

---

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.