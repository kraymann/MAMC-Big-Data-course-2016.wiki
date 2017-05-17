
***
# Welcome to the MAMC-Big-Data-course-2017 wiki!
## Qiime workflow
### Part 1: Sample dataset

#### 1. Download **Sample_dataset/** folder from Google drives:  

> Sample_dataset/ also contains **concat_fastas.py**, **extract_fastas.sh**, **join.py**, **pick_params_97.txt**, **split_libraries.sh**, **97_otus_16S.fasta**, **consensus_taxonomy_all_levels.txt**, and the folder **reads/**

* The **reads/** folder :contains files downloaded from GSAF
    *  forward and reverse reads + barcodes
> This is only a small subsample to show you how to process the reads

2. Use terminal to go into **Sample_dataset/** folder

    <details> 

    `cd Desktop/`

    `cd Sample_dataset/`

    </details>


3. Make folders **forward/** and **reverse/** inside the **reads/** folder

    <details> 
    
    `cd reads/`
    
    `mkdir forward`
    
    `mkdir reverse`

    </details>

4. Move the forward and reverse reads into the folders **forward/** and **reverse/**, respectively

    <details> 

    `mv *_R1_001.fastq forward/`

    `mv *_R2_001.fastq reverse/`

    </details>

5. Go back to the main folder **Sample_dataset/** and launch **macqiime**

    <details> 

    `cd ../`

    `macqiime`

    </details>

* You can find all qiime scripts @ http://qiime.org/scripts/

6. **Join the paired ends (forward and reverse)**

    * **join_paired_ends.py** [options]
    * See options @ http://qiime.org/scripts/join_paired_ends.html
        * We will use default options
    * To join all individual files at once we can use my personal python script to run a loop on the files **(join.py)**

    Run python script join.py

    <details> 

    `python join.py`

    </details>

> This will create a folder called joined_reads/ which will be located in the folder Sample_dataset/

_Check out what is inside join.py_
   
<details> 

` import os`
        
`files = os.listdir('reads/forward/')`

`for sens in files:`
	
`rev = sens.replace('R1_001','R2_001')`

`print sens," ",rev`

`os.system('join_paired_ends.py -f reads/forward/' + sens + '  -r  reads/reverse/' + rev + ' -o joined_reads/' + sens )`

</details>

7. **Quality filter the reads (PHRED score)**

    * **split_libraries.py** [options]
    * Can look at options @ http://qiime.org/scripts/split_libraries_fastq.html
    * We will use split_libraries.py to quality filter the reads (PHRED score Q=20)
    * split_libraries.py is also used for demultiplexing the data but GSAF demultiplexes the data for us
    * To run split_libraries.py **on all files in the folder** you can use my personal csh script **(split_libraries.sh)**
        * If you use **split_libraries.sh** you must edit the csh script in order to change the parameters for the qiime script **split_libraries.py** 
    * This script will create new folders called clean/ (e.g. **Sample_dataset/joined_reads/ 93_S114_L001_R1_001.fastq/clean**)
    
    Run my csh script split_libraries.sh

    <details> 

    `csh split_libraries.sh`

    </details>

> **clean/** folders contain the filtered fasta file for each sample, a histogram file of the sequence distributions before filtering, and a summary of the filtering

8. **Concatenate all the reads together into one fasta file**

> This can be done in other ways but I created a csh and python script to extract and concatenate the files

**csh extract_fastas.sh**

* This script will move the seq.fna files out of the clean/ folders

**python concat_fastas.py**

* This script will concatenate all the **seq.fna** files into one fasta file which contains all the quality filtered sequences for all of the samples **Sample_dataset/concat.fna**

_Check out what is inside concat_fastas.py_
 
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

_Check out what is inside extract_fastas.sh_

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


9. **Remove chimeric sequences (runtime ~2 min)**

    * **identify_chimeric_seqs.py** [options]
    * Can look at options @ http://qiime.org/scripts/identify_chimeric_seqs.html
    * Must have a reference database (e.g. silva or greengenes)
        * http://greengenes.secondgenome.com/downloads
        * http://www.arb-silva.de/download/archive/qiime/
            * We are using the latest version of the Silva 16S database
    * There are many different methods for removing chimeras but we will use the usearch method (usearch6.1 must be installed and renamed usearch61 for this program to work)
        * We have already installed usearch for you

Command line:
    `identify_chimeric_seqs.py -i concat.fna -m usearch61 -o checked_chimeras/ -r 97_otus_16S.fasta`

10. **Filter the concatenated fasta to remove all identified chimeric sequences**
    * **filter_fasta.py** [options]      
    * See options @ http://qiime.org/scripts/filter_fasta.html

Command line:
    `filter_fasta.py -f concat.fna  -s checked_chimeras/chimeras.txt -n -o seqs_chimeras_filtered.fna`

* produces the filtered fasta file **Sample_dataset/seqs_chimeras_filtered.fna**

> Note: There are many other programs for filtering chimeras (see class slides)

11. **Pick OTUs (runtime ~ 5 min)**
    * To learn about the different OTU picking strategies you can go to http://qiime.org/tutorials/otu_picking.html
    * With open reference and closed reference OTU picking you need to use a reference database (e.g. **Greengenes**, **RDP**, or **Silva**)
    * We will use **open reference** OTU picking in Qiime with **UCLUST** using the **Silva** database
        * **pick_open_reference_otus.py** [options]
        * See options @ http://qiime.org/scripts/pick_open_reference_otus.html

> **Qiime default clustering method is uclust** 

> **UCLUST may not be the best clustering method (see class slides)**

> **pick_open_reference_otus.py** default removes any OTUs with less than 2 sequences
>* You can also prefilter to remove anything below a certain identiy threshold (e.g. 60%). This will double the computational time but will remove contamination


* Output files from open reference OTU picking
    * Folder **OTUs_97/**
        * Folders with OTU picking steps
        * Folder with taxonomic assignments (uclust_assigned_taxonomy)
            * Used Silva database for taxonomic assignment (see parameters file pick_params_97.txt)
        * Folder with pynast aligned sequences (pynast_aligned_seqs)
        * Alignments are of representative sequences (1 rep. per OTU)
        * Several .biom files
        * otu_table_mc2_w_tax_no_pynast_failures.biom should be used for all subsequent analyses
        * See info on biom files @ http://qiime.org/tutorials/working_with_biom_tables.html





12. 


