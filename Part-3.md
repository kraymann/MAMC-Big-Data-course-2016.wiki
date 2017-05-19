
## VSEARCH
***

### Part 3: Using Vsearch for chimera checking and OTU clustering

#### 1. Download Vsearch folder from Google drives and save it on the Desktop: https://drive.google.com/open?id=0B3bFCUMfGu-lQzJkcXZrMHpyWVk

This folder only contains four files **concat.fna**, **mesas-uc2clust**, **97_otus_16S.fasta** and **consensus_taxonomy_all_levels.txt**

Click details to see file information:

<details>

**concat.fna** - Fasta file containing the paired quality filtered reads (obtained from **Qiime** workflow- **Steps 4-6 above**) No chimeras have been removed!

**mesas-uc2clust** is a python script used to convert the vsearch output file **.uc** to a text file

**97_otus_16S.fasta** is the 16S reference database from **Silva**

**consensus_taxonomy_all_levels.txt** is the 16S reference taxonomy database from **Silva**


</details> 
*

We have installed **VSEARCH** for you
* You can download and install **VSEARCH** here: https://github.com/torognes/vsearch

**VSEARCH is an open source and free of charge multithreaded 64-bit tool for processing and preparing metagenomics, genomics and population genomics nucleotide sequence data (Rognes et al. 2016). It is designed as an alternative to the widely used USEARCH tool (Edgar, 2010).**


#### 2. Dereplicate sequences using full-length matching
* **vsearch -derep_fulllength** [options]
* See info here: http://drive5.com/usearch/manual6/derep_fulllength.html

Command line:

`vsearch -derep_fulllength <input_fasta> -output <output_fasta> -sizeout -minseqlength <#> -threads <#>`

Click details for cheats:
<details>

`vsearch -derep_fulllength concat.fna -output apes.unique.fna -sizeout -minseqlength 75 -threads 4`

</details>

#### 3. De novo chimera detection using UCHIME
* **vsearch -uchime_denovo** [options]
* See info here: http://drive5.com/usearch/manual6/uchime_denovo.html
* Use the fasta generated from **Step 2** as input file

Command line:

`vsearch -uchime_denovo <input_fasta> --nonchimeras <output_fasta> -threads <#>`

Click details for cheats:
<details>

`vsearch -uchime_denovo apes.unique.fna --nonchimeras apes.unique.nochimeras.fasta -threads 4`

</details>

#### 4. Sort sequences by abundance and remove singletons
* **vsearch -sortbysize** [options]
* See info here: http://drive5.com/usearch/manual6/sortbysize.html
* Use the fasta generated from **Step 3** as input file

Command line:

`vsearch -sortbysize <input_fasta> -output <output_fasta> -minsize <#> -threads <#>`

Click details for cheats:
<details>

`vsearch -sortbysize apes.unique.nochimeras.fasta -output apes.unique.nochimeras.sorted.fasta -minsize 2 -threads 4`


</details>

#### 5. Make new directory vsearch_97

`mkdir vsearch_97`

#### 6. Cluster sequences
* **vsearch -cluster_smallmem** [options]
* See info here: http://drive5.com/usearch/manual6/cluster_smallmem.html
* Use the fasta generated from **Step 4** as input file

Command line:

`vsearch -cluster_smallmem <input_fasta>  --id <#> --consout <output_fasta> --usersort -threads <#>`

Click details for cheats:

<details>

`vsearch -cluster_smallmem apes.unique2.nochimeras.sorted.fasta  --id 0.97 --consout Usearch61_vsearch_97/Vsearch_97otus_rep_set.fasta --usersort -threads 4`

</details>

#### 7. Find all sequences with >97% identity to reference sequence in the original read file
* **vsearch -usearch_global** [options]
* See info here: http://drive5.com/usearch/manual6/usearch_global.html

Command line:

`vsearch -usearch_global <input_fasta> -db <input_fasta> -id 0.97 -uc <input_uc> -threads <#>`

Click details for cheats:

<details>

`vsearch -usearch_global concat.fna -db vsearch_97/Vsearch_97otus_rep_set.fasta -id 0.97 -uc vsearch_97/apes_vsearch.97map.uc -threads 4`

</details>

#### 8. Convert uc file to text file
* **python mesas-uc2clust**
* You can download mesas-uc2clust by entering `wget https://github.com/neufeld/MESaS/raw/master/scripts/mesas-uc2clust` into the command line.
    * We already provided you with this file

Command line: 

`python mesas-uc2clust <input_uc> <output_txt>`

Click details for cheats:

<details>

`python mesas-uc2clust vsearch_97/apes_vsearch.97map.uc vsearch_97/apes_seqs_97otus.txt`

</details>
*

**ONCE YOU HAVE DONE ALL THESE STEPS YOU CAN PROCEED TO DO ALL SUBSEQUENT ANALYSES IN QIIME!!!**

**SEE BELOW FOR EXAMPLES OF HOW TO PROCEED.......**

Launch `macqiime`

Assign taxonomy

`assign_taxonomy.py -i vsearch_97/apes_vsearch_97otus_rep_set.fasta -r 97_otus_16S.fasta -t consensus_taxonomy_all_levels.txt -o vsearch_97/assigned_taxonomy`

Make OTU biom table

`make_otu_table.py -i vsearch_97/apes_seqs_97otus.txt -t vsearch_97/assigned_taxonomy/apes_vsearch_97otus_rep_set_tax_assignments.txt -o vsearch_97/otu_table_vsearch_usearch.biom`

Align reference sequences

`parallel_align_seqs_pynast.py -i vsearch_97/vsearch_97otus_rep_set.fasta -o vsearch_97/pynast_aligned_seqs -O 4`

Make phylogeny of reference sequences

`make_phylogeny.py -i vsearch_97/pynast_aligned_seqs/vsearch_97otus_rep_set_aligned.fasta -o vsearch_97/vsearch_rep_set.tre -t fasttree`

**Now you can filter the biom table, rarefy, perform alpha and beta diversity analyses, etc.....**

#### Challange: Compare the number of OTUs generated from Part 1 and Part 3 before and after filtering. 

### And finally, the golden secret, you can use the Qiime script core_diversity_analyses.py to rarefy and perform alpha and beta diversity analyses all in one step!!! Most of the analysis this workflow does by default will not help answer specific questions. It is more of a way to analyze your data at a glace by running every command at once. However, you can change the parameters to make it more complex using a parameters file. See details here: http://qiime.org/scripts/core_diversity_analyses.html!!!!!!










