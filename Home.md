
***
# Welcome to the MAMC-Big-Data-course-2017 wiki!
## Qiime workflow
***


### Part 1: Sample dataset

#### 1. Download **Sample_dataset/** folder from Google drives and put it on the Desktop:  

**Sample_dataset/** contains **concat_fastas.py**, **extract_fastas.sh**, **join.py**, **pick_params_97.txt**, **split_libraries.sh**, **97_otus_16S.fasta**, **consensus_taxonomy_all_levels.txt**, and the folder **reads/**

Click on details to read a description of each of the files:
    
<details>

**join.py** (my personal **python** script that goes into each sample folder and runs the **qiime** script **join_paired_ends.py** in a loop)

**split_libraries.sh** (my personal **csh** script that runs the qiime script split_libraries.py in a loop)

**extract_fastas.sh** (my personal **csh** script that extracts all the cleaned fasta files from the individual sample folders)

**concat_fastas.py** (my personal **python** script that concatenates all the individual fasta files into one large file)

**pick_params_97.txt** (file that I created to specify parameters- this is required if you want to change default parameters for some of the **qiime** scripts)

**97_otus_16S.fasta** (this is the 16S 97% reference database downloaded from **Silva**)

**consensus_taxonomy_all_levels.txt** (this is the 16S 97% reference taxonomy file downloaded from **Silva**)

</details>
*

The **reads/** folder :contains fastq sequence files downloaded from the Genome Sequencing Facility at UT (GSAF)
*  Illumina MiSeq 2X250: paired end reads

> NOTE: This is only a small subsample to show you how to process the reads in Qiime. In some cases you might have to demultiplex your samples. In Qiime, this is done with split_libraries.py (see Step 7 and instructions @ http://qiime.org/scripts/split_libraries_fastq.html)

#### 2. Use terminal to go into **Sample_dataset/** folder

Click details for cheats:

<details> 

The terminal can be found in the **Applications/utilities** folder.

Open it and enter the following command lines:
 
`cd`

`cd Desktop/`

`cd Sample_dataset/`

</details>


#### 3. Make folders **forward/** and **reverse/** inside the **reads/** folder

Click details for cheats:
<details> 
    
`cd reads/`
    
`mkdir forward`
    
`mkdir reverse`

</details>

#### 4. Move the forward and reverse reads into the folders **forward/** and **reverse/**, respectively

Click details for cheats:
<details> 

`mv *_R1_001.fastq forward/`

`mv *_R2_001.fastq reverse/`

</details>

#### 5. Go back to the main folder **Sample_dataset/** and launch `macqiime`

**You can find all qiime scripts @ http://qiime.org/scripts/**

Click details for cheats:
<details> 

`cd ../`

`macqiime`

</details>


#### 6. Join the paired ends (forward and reverse)

* **join_paired_ends.py** [options]
* See options @ http://qiime.org/scripts/join_paired_ends.html
    * We will use default options
    * `join_paired_ends.py -f <forward_read_file> -r <reverse_read_file> -o <output_directory>`
        
        * **NOTE:** You might not want to use default options on your own dataset!!
    * You can individually join each of the forward and reverse reads. This is feasible with only a few samples. However, if you have hundreds of samples it would be more efficient to find another way........so.... 
        * If you want to join all individual files at once you can use my personal python script to run a loop on the files **(join.py)**
        * Or, of course, you could write your own script to do this

    Run python script join.py
    
    Click details for cheats:
    <details> 

    `python join.py`
    
    > This will create a folder called **joined_reads/** which will be located in the folder **Sample_dataset/**

    </details>



_Check out what's is inside join.py_
   
<details> 

` import os`
        
`files = os.listdir('reads/forward/')`

`for sens in files:`
	
`rev = sens.replace('R1_001','R2_001')`

`print sens," ",rev`

`os.system('join_paired_ends.py -f reads/forward/' + sens + '  -r  reads/reverse/' + rev + ' -o joined_reads/' + sens )`

</details>

#### 7. Quality filter the reads

* **split_libraries.py** [options]
* See options @ http://qiime.org/scripts/split_libraries_fastq.html
* We will quality filter the reads using min PHRED score Q20 (-q 19) **NOT DEFAULT**
    * `split_libraries_fastq.py -i <input_fastq> -q 19 -o <output_directory> --barcode_type 'not-barcoded'`

* **split_libraries.py** is also used for demultiplexing the data but GSAF demultiplexes the data for us
* To run **split_libraries.py** on **all files** in the folder you can use my personal csh script **(split_libraries.sh)**
* If you use **split_libraries.sh** you must edit the **csh** script in order to change the parameters for the **qiime** script **split_libraries.py** 

> **NOTE: PLEASE TAKE A LOOK AT THESE OPTIONS!!! WE ARE USING DEFAULT OPTIONS AND NOT UTILIZING ALL THE FUNCTIONS OF THIS PROGRAM! YOU MAY NEED TO CHANGE OPTIONS OR ADD PARAMETERS FOR YOUR OWN DATASETS! ESPECIALLY IF YOUR READS ARE NOT DEMULTIPLEXED!**
    
Run my **csh** script **split_libraries.sh**

Click details for cheats:

<details> 

`csh split_libraries.sh`

> * This script will create new folders called **clean/** (e.g. **Sample_dataset/joined_reads/93_S114_L001_R1_001.fastq/clean**)
> * The **clean/** folders contain the filtered fasta file for each sample, a histogram file of the sequence distributions before filtering, and a summary of the filtering.

</details>
   

#### 8. Concatenate all the reads together into one fasta file

> NOTE: This can be done in other ways but I created a **csh** and **python** script to extract and concatenate the files. You might prefer to write your own scripts for these steps. 

First run **extract_fastas.sh** and then run **concat_fastas.py**

Click on details for cheats:

<details>

`csh extract_fastas.sh`

* This script will move the seq.fna files out of the clean/ folders

`python concat_fastas.py`

* This script will concatenate all the **seq.fna** files into one fasta file which contains all the quality filtered sequences for all of the samples **Sample_dataset/concat.fna**


</details>
*



_Click details to check out what's is inside **concat_fastas.py**_
 
<details> 
    
`import os`

`liste = os.listdir('joined_reads')`
 
`print liste`

`h=open('concat.fna','w')`

`for folder in liste:`
	
    if folder.endswith('fastq'):
		
        print folder
	
        f=open('joined_reads/' + folder + '/seqs.fna' ,'r'  )
	
        for l in f:
	
            h.write(l)
		

        f.close()


h.close()

</details>
*

_Click details to check out what's is inside **extract_fastas.sh**_

<details> 

`cd joined_reads/`

`set folder = '*.fastq'`

`echo $folder`

`foreach i ($folder)`

    cd $i

    cd clean/

    set files = `ls *.fna`

    echo $files

    foreach k ($files)

        mv -f $k ../

    end

    cd ../../

`end`

</details>


#### 9. Remove chimeric sequences (runtime ~2 min)

* **identify_chimeric_seqs.py** [options]
* See options @ http://qiime.org/scripts/identify_chimeric_seqs.html
* Must have a reference database (e.g. **Silva** or **GreenGenes**)
    * http://greengenes.secondgenome.com/downloads
    * http://www.arb-silva.de/download/archive/qiime/
        * We are using the **Silva** 16S database
* There are many different methods for removing chimeras but we will use the **USEARCH** method (**usearch6.1** must be installed and renamed **usearch61** for this program to work)
    * We have already installed usearch for you and renamed it

Command line:

`identify_chimeric_seqs.py -i <input_file> -m <method> -o <output_folder> -r <reference_database>`

Click details for cheats:
<details>

`identify_chimeric_seqs.py -i concat.fna -m usearch61 -o checked_chimeras/ -r 97_otus_16S.fasta`

</details>


#### 10. Filter the concatenated fasta to remove all identified chimeric sequences
* **filter_fasta.py** [options]      
* See options @ http://qiime.org/scripts/filter_fasta.html
* Instructions on chimera checking can be found here: http://qiime.org/tutorials/chimera_checking.html

Command line:

`filter_fasta.py -f <input_fasta> -s <list_seq_identifiers> -n -o <output_file>`

> NOTE: DO NOT FORGET THE **-n**. It tells the script that the list of sequence identifiers you provided with **-s** need to be **REMOVED** not maintained

Click details for cheats:

<details>

`filter_fasta.py -f concat.fna  -s checked_chimeras/chimeras.txt -n -o seqs_chimeras_filtered.fna`

* produces the filtered fasta file **Sample_dataset/seqs_chimeras_filtered.fna**

</details>
*

> NOTE: There are many other programs for filtering chimeras (see class slides)

#### 11. Pick OTUs (runtime ~ 5 min)
* To learn about the different OTU picking strategies you can go to http://qiime.org/tutorials/otu_picking.html
* With open reference and closed reference OTU picking you need to use a reference database (e.g. **Greengenes**, **RDP**, or **Silva**)
* We will use **open reference** OTU picking in Qiime with **UCLUST** using the **Silva** database
    * **pick_open_reference_otus.py** [options]
    * See options @ http://qiime.org/scripts/pick_open_reference_otus.html

Run **pick_open_reference_otus.py**

Command line:

`pick_open_reference_otus.py -i <input_fasta> -o <output_directory> -r <reference_database> -p <parameters_file>`

Click details for cheats:

<details>

`pick_open_reference_otus.py -i seqs_chimeras_filtered.fna -o OTUs_97 -r 97_otus_16S.fasta -p pick_params_97.txt`

</details>
*

> **NOTE: Qiime default clustering method is UCLUST** 

> **UCLUST may not be the best clustering method (see class slides)**

> **pick_open_reference_otus.py** default removes any OTUs with less than 2 sequences
>* You can also prefilter to remove anything below a certain identiy threshold (e.g. 60%). This will double the computational time but will remove contamination


* Output files from open reference OTU picking
    * Folder **OTUs_97/**
        * Folders with OTU picking steps
        * Folder with taxonomic assignments **(uclust_assigned_taxonomy)**
            * Used **Silva** database for taxonomic assignment (see **parameters file pick_params_97.txt**)
        * Folder with pynast aligned sequences **(pynast_aligned_seqs)**
        * Alignments of representative sequences (1 representative sequence per OTU)
        * Several .biom files
        * **otu_table_mc2_w_tax_no_pynast_failures.biom** should be used for all subsequent analyses
            * See info on biom files @ http://qiime.org/tutorials/working_with_biom_tables.html
*****


### Part 3: Using Vsearch for chimera checking and OTU clustering

#### 1. Download Vsearch folder from Google drives and save it on the Desktop:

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










