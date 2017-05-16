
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