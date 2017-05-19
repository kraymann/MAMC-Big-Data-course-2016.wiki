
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

### Part 2: Analyzing an empirical dataset

#### Download **Apes/** folder from Google drives and put it on the Desktop: 

Now we will analyze a real dataset of the gut microbiomes of humans, chimps, bonobos, gorillas, and orangutans based on the V4 region of 16S rDNA

* Because this dataset it much larger we have provided you with files following OTU picking **Step 11**

In **Apes/** folder you should have the files **sample_map.txt**, **rep_set.tre**, **rep_set.fna**, **97_otus_16S.fasta**, **sorted_list.txt**, **pick_params_97.txt** and **otu_table.biom**

Click details to see information about files:
<details>

**sample_map.txt** (This is a mapping file that contains the metadata for our samples. For your own data you will have to create this file yourselves)

**rep_set.tre** (This is a tree of the representive OTUs generated from **pick_open_reference_otus.py**)

**rep_set.fna** (This is an alignment of the representative OTUs generated from **pick_open_reference_otus.py**)

**97_otus_16S.fasta** (This is the **Silva** 16S reference database)

**sorted_list.txt** (This is a text file with the names of our samples in the order we want them to be displayed in figures. If you do not sort your samples they will be randomly located in the plots)

**pick_params_97.txt** (This is the parameter file that is required if you want to change the default parameters for some of the qiime scripts)
**otu_table.biom** (This is the biom file from **pick_open_reference_otus.py**)

</details>
*

* **otu_table.biom** was originally called **otu_table_mc2_w_tax_no_pynast_failures.biom** but I renamed it because that’s a very long file name!
* Remember **otu_table_mc2_w_tax_no_pynast_failures.biom** is the file you obtain from **pick_open_reference_otus.py** that you want to use for subsequent analyses

Use the terminal to go into the **Apes/** folder and launch **macqiime**

Click details for cheats:

<details>

`cd`

`cd Desktop/`

`cd Apes/`

`macqiime`

</details>


#### 12. Summarize the biom table to get information about the samples

* **biom summarize-table** [options]
* Examples @ http://biom-format.org/documentation/summarizing_biom_tables.html

Command line: 

`biom summarize-table -i <input_biom_file> -o <output_txt_file>`

Click details for cheats:

<details>

`biom summarize-table -i otu_table.biom -o otu_table_sum.txt`

* Creates a file **Apes/otu_table_sum.txt**

</details>
*

Open the text file and look at the information

> Note: Every time you make a new biom table you will want to summarize it so you can check for changes

#### 13. Remove any sequences coming from contamination (i.e. mitochondrial or chloroplasts) as well as any unassigned reads
* **filter_taxa_from_otu_table.py** [options]
* See options @ http://qiime.org/scripts/filter_taxa_from_otu_table.html

> **NOTE: Silva database has different format for naming taxa than the Qiime default (example: D_0__Bacteria;D_1__Proteobacteria;D_2__Alphaproteobacteria;D_3__Rickettsiales;D_4__Mitochondria)**

Command line: 

`filter_taxa_from_otu_table.py -i <input_biom> -o <output_biom> -n <comma,separated,list,of,taxa,to,discard>`

Cheat:
<details>

`filter_taxa_from_otu_table.py -i otu_table.biom -o otu_table_taxa_filtered.biom -n Unassigned, D_2__Chloroplast, D_4__Mitochondria`

* Produces a new biom table **Apes/otu_table_taxa_filtered.biom**

</details>


#### 14. Summarize the filtered biom file

Command line:

`biom summarize-table -i <input_biom_file> -o <output_txt_file>`

Click details for cheats:
<details>

`biom summarize-table -i otu_table_taxa_filtered.biom -o otu_table_taxa_filtered_sum.txt`

</details>
*

Open the original and the new summarized biom text files and compare them
* You should see a difference in number of observations and the total counts

#### 15. Remove low abundance sequences (avoid sequencing errors)
* **filter_otus_from_otu_table.py** [options]  
* See options @ http://qiime.org/scripts/filter_otus_from_otu_table.html

Command line:

`filter_otus_from_otu_table.py -i <input_biom> -n <#> -o <output_biom>`

* Produces a new filtered biom table

Click details for cheats:

<details>

`filter_otus_from_otu_table.py -i otu_table_taxa_filtered.biom -n 10 -o otu_table_taxa_otus_filtered.biom`

</details>


#### 16. **Summarize the filtered biom table**

Command line:

`biom summarize-table -i <input_biom_file> -o <output_txt_file>`

Click details for cheats:

<details>

`biom summarize-table -i otu_table_taxa_otus_filtered.biom -o otu_table_taxa_otus_filtered_sum.txt`

</details>
*

Open the original and the new summarized biom text files and compare them
* You should see a difference in number of observations and the total counts

#### 17. Rarefy the samples to multiple read depths (runtime ~ 2min)
* **multiple_rarefactions.py** [options]
* See options @ http://qiime.org/scripts/multiple_rarefactions.html

Command Line:

`multiple_rarefactions.py -i <input_biom> -m <#> -x <#> -s <#> -n <#> -o <output_directory>`

Click details for cheats:
<details>

`multiple_rarefactions.py -i otu_table_taxa_otus_filtered.biom -m 0 -x 20000 -s 1000 -n 5 -o rare_0-20000/`

> * Creates a folder Apes/rare_0_20000/ with all the rarefied steps

</details>


#### 18. Calculate alpha diversity metrics on multiple rarefactions (runtime ~ 2min)
* **alpha_diversity.py** [options]
* See options @ http://qiime.org/scripts/alpha_diversity.html
    * We will calculate alpha diversity using the following metrics: **observed otus**, **chao1**, **Faith’s phylogenetic distance (PD_whole_tree)**, and **Shannon’s H**
   * Details about the alpha diversity measures available in **Qiime** can be found here: http://scikit-bio.org/docs/latest/generated/skbio.diversity.alpha.html

Command line:

`alpha_diversity.py -i <input_directory> -o <output_directory> -t <input_tree> -m <methods>`

Click details for cheats:

<details>

`alpha_diversity.py -i rare_0-20000/ -o alpha_rare/ -t rep_set.tre -m observed_otus,chao1,PD_whole_tree,shannon`

> * Creates a folder Apes/alpha_rare/ with the alpha diversity metrics calculated on the rarefied samples

</details>


#### 19. Collate alpha diversity files
* **collate_alpha.py** [options]
* See options @ http://qiime.org/scripts/collate_alpha.html

Command Line

`collate_alpha.py -i <input_directory> -o <output_directory>`

Click details for cheats:
<details>

`collate_alpha.py -i alpha_rare/ -o alpha_collated/`

> * Creates a folder Apes/alpha_collated/ with all the alpha diversity metrics collated

</details>


#### 20. Make rarefaction plots to determine final read depth
* **make_rarefaction_plots.py** [options]
* See options @ http://qiime.org/scripts/make_rarefaction_plots.html
* You **NEED MAPPING FILE** to run this script!!! 
* You can find information on the mapping file format here: http://qiime.org/documentation/file_formats.html
* We have provided you with a mapping file for the dataset: **sample_map.txt**

Command line:

`make_rarefaction_plots.py -i <input_directory> -m <input_mappingfile> -o <output_directory>`

Click details for cheats:
<details>

`make_rarefaction_plots.py -i alpha_collated/ -m sample_map.txt -o rare_plots`

> * Creates a folder Apes/rare_plots/
> * In the folder Apes/rare_plots/ you will find an html with all the rarefaction plots as well as a folder average_plots/with the plots in .png format


</details>
*

* You can click on the **html** file and see all the results
    * You should look at observed_otus based on sample ID and compare this to **otu_table_taxa_otus_filtered_sum.txt**
        * This will give you an idea of what cutoff to use for your final rarefactions (find a balance between losing some samples and having enough read depth to capture full diversity)

#### 21. Rarefy to specified read depth
* **single_rarefaction.py** [options]
* See options @ http://qiime.org/scripts/single_rarefaction.html
* We will choose a read depth of 10,000 (starts to plateau and excludes only 7 samples)

Command line:

`single_rarefaction.py -i <input_biom> -d <#> -o <output_biom>`

Click details for cheats:

<details>

`single_rarefaction.py -i otu_table_taxa_otus_filtered.biom -d 10000 -o otu_table_even10000.biom`

> * Creates rarefied biom table **Apes/otu_table_even10000.biom**

</details>

#### 22. Summarize the rarefied biom table

Command line:

`biom summarize-table -i <input_biom> -o <output_biom>`

Click details for cheats:

<details>

`biom summarize-table -i otu_table_even10000.biom -o otu_table_even10000_sum.txt`

> * Open summarized biom file Apes/otu_table_even10000_sum.txt (all samples should have 10,000 reads)

</details>

#### 23. Sort OTU table and add taxonomic data
This will specify the order of your samples for plotting the data
* We have provided you with a text file with the samples ordered by species: **Apes/sorted_list.txt** (you will need to create this list for your own data)

* **sort_otu_table.py** [options]
* See options @ http://qiime.org/scripts/sort_otu_table.html

Command line:

`sort_otu_table.py -i <input_biom> -o <output_biom> -l <sorted_list.txt>`

Click details for cheats:
<details>

`sort_otu_table.py -i otu_table_even10000.biom -o otu_table_sorted10000.biom -l sorted_list.txt`

> * Creates sorted biom file Apes/otu_table_sorted10000.biom

</details>

#### 24. Convert biom file to tabular format

This step creates a tabular OTU table that can be used in other programs

* Get info @ http://biom-format.org/documentation/biom_conversion.html

Command lines:

`biom convert -i <input_biom> -o <output_biom> --to-tsv --table-type="OTU table"`

Click details for cheats:

<details>

`biom convert -i otu_table_sorted10000.biom -o otu_table_sorted10000.txt --to-tsv --table-type="OTU table"`

> * Creates a file called Apes/otu_table_sorted10000.txt (tabular txt file)

</details>


#### 25. Calculate alpha diversity at final read depth
* **alpha_diversity.py** [options]
* See options @ http://qiime.org/scripts/alpha_diversity.html
    * We will calculate alpha diversity using the following metrics: **observed otus**, **chao1**, **Faith’s phylogenetic distance (PD_whole_tree)**, and **Shannon’s H**
   * Details about the alpha diversity measures available in **Qiime** can be found here: http://scikit-bio.org/docs/latest/generated/skbio.diversity.alpha.html

Command line

`alpha_diversity.py -i <input_biom> -m <methods> -o <output_txt> -t <input_tree>`

Click details for cheats:

<details>

`alpha_diversity.py -i otu_table_sorted10000.biom -m observed_otus,chao1,PD_whole_tree,shannon -o alpha_even10000.txt -t rep_set.tre`

> * Creates a file called **Apes/alpha_even10000.txt** (tabular txt file with a column for each metric)

</details>

#### 26. Determine the representation of taxonomic groups within each sample
* **summarize_taxa.py** [options]
* See options @ http://qiime.org/scripts/summarize_taxa.html

Command line:

`summarize_taxa.py -i <input_biom> -o <output_directory>`

Click details for cheats:
<details>

`summarize_taxa.py -i otu_table_sorted10000.biom -o taxa_summary`

> * Creates a folder **Apes/taxa_summary/** with contains a txt and biom file for the taxonomic levels (phylum, class, order, family, genus)

</details>

#### 27. Plot taxa summary at various phylogenetic levels (bar & area graphs)
* **plot_taxa_summary.py** [options]
* See options @ http://qiime.org/scripts/plot_taxa_summary.html
* This scripts uses the results from **Step 26** and creates a folder with html files (bar and area graphs) plus folders containing pngs, raw data, etc.
* You can plot the taxa at different levels
    * Phylum = L2, Class = L3, Order = L4, Family = L5, Genus = L6

Command line:

`plot_taxa_summary.py -i <input_file> -l <taxa_level> -o <output_directory> `

Click details for cheats:
<details>

`plot_taxa_summary.py -i taxa_summary/otu_table_sorted10000_L2.txt -l phylum -o taxa_phylum_charts `

`plot_taxa_summary.py -i taxa_summary/otu_table_sorted10000_L3.txt -l class -o taxa_class_charts`

`plot_taxa_summary.py -i taxa_summary/otu_table_sorted10000_L4.txt -l order -o taxa_order_charts`

`plot_taxa_summary.py -i taxa_summary/otu_table_sorted10000_L5.txt -l family -o taxa_family_charts`

`plot_taxa_summary.py -i taxa_summary/otu_table_sorted10000_L6.txt -l genus -o taxa_genus_charts`

</details>


#### 28. Plot taxa summary by species at various phylogenetic levels
* **summarize_taxa_through_plots.py** [options]
* See options @ http://qiime.org/scripts/summarize_taxa_through_plots.html

Command line:

`summarize_taxa_through_plots.py -o <output_directory> -i <input_biom> -m <mapping_file> -c <category>`

Click details for cheats:
<details>

`summarize_taxa_through_plots.py -o taxa_summary_by_species -i otu_table_sorted10000.biom -m sample_map.txt -c Description`

> * Creates a folder **Apes/taxa_summary_by_species/** with html files (bar and area) plus folders containing pngs, raw data, etc.

</details>


#### 29. Make new representative sequence fasta file from the filtered & rarified biom table
* **filter_fasta.py** [options]
* See options @ http://qiime.org/scripts/filter_fasta.html

Command line:

`filter_fasta.py -f <rep_set_fasta> -b <sorted_biom> -o <output_fasta>`

Click details for cheats:
<details>

filter_fasta.py -f rep_set.fna -b otu_table_sorted10000.biom -o final_rep_set10000.fna

> * Creates a new fasta file with representative sequences Apes/ final_rep_set10000.fna

</details>


#### 30. Align representative sequences from **Step 29** (runtime ~5-10 minutes)
* **align_seqs.py** [options]
* See options @ http://qiime.org/scripts/align_seqs.html

> NOTE: Qiime default alignment method is PyNAST

Command line: 

`align_seqs.py -i <input_fasta>`

Click details for cheats:
<details>

`align_seqs.py -i final_rep_set10000.fna`

> * PyNAST aligned sequences will go into folder Apes/pynast_aligned/

</details>


#### 31. Make phylogenetic tree with representative sequences
* **make_phylogeny.py** [options]
* See options @ http://qiime.org/scripts/make_phylogeny.html

Command line:

`make_phylogeny.py -i <input_align_fasta> -o <output_tree>`

> You can open the tree in **Seaview** or **FigTree** to visualize


Click details for cheats:

<details>

`make_phylogeny.py -i pynast_aligned/final_rep_set10000_aligned.fasta -o final_rep_set10000.tre`

> * Creates a tree **Apes/final_rep_set10000.tre**

</details>

#### 32. Perform Unifrac principle components analysis (PCoA)
* **beta_diversity_through_plots.py** [options]
* See options @ http://qiime.org/scripts/beta_diversity_through_plots.html

Command line:

`beta_diversity_through_plots.py -i <input_biom> -m <mapping_file> -t <input_tree> -o <output_directory>`

* Creates matices of unifrac distances as well as emperor html 3D PCoA plots
* You can open the 3D html plots to view the results in 3D
    * You can mess around with the settings to look at the results based on metadata parameters (e.g color by)

Click details for cheats:
<details>

`beta_diversity_through_plots.py -i otu_table_sorted10000.biom -m sample_map.txt -t final_rep_set10000.tre -o Beta_Unifrac_PCoA`

</details>


#### 33. Make 2D PCoA plots
* **make_2d_plots.py** [options]
* See options @ http://qiime.org/scripts/make_2d_plots.html

Command line:

make_2d_plots.py -i <input_file> –m <mapping_file> -o <output_directory> -b <category>

* Creates folders corresponding to the classifcations used (e.g. Description, Genus, Category). You will have a png and eps file for each PCoA plot (axes 1&2, 2&3, and 1&3).

Click details for cheats:

<details>

Weighted unifrac

`make_2d_plots.py -i Beta_Unifrac_PCoA/weighted_unifrac_pc.txt –m sample_map.txt -o Unifrac_2D_weighted -b 'Description','Genus','Category'`

Weighted unifrac

`make_2d_plots.py -i Beta_Unifrac_PCoA/unweighted_unifrac_pc.txt –m sample_map.txt -o Unifrac_2D_unweighted -b 'Description','Genus','Category'`

</details>

#### 34. Build a UPGMA tree comparing samples

* **upgma_cluster.py** [options]
* See options @ http://qiime.org/scripts/upgma_cluster.html

Command line:

`upgma_cluster.py -i <input_file> -o <output_tree>`

> NOTE: You can visualize the tree in **Seaview** or **Figtree**

Click details for cheats:
<details>

`upgma_cluster.py -i Beta_Unifrac_PCoA/unweighted_unifrac_dm.txt -o UPGMA_unweighted_unifrac.tree`

> * Creates a tree **Apes/UPGMA_unweighted_unifrac.tree**

`upgma_cluster.py -i Beta_Unifrac_PCoA/weighted_unifrac_dm.txt -o UPGMA_weighted_unifrac.tree`

> * Creates a tree **Apes/UPGMA_weighted_unifrac.tree**

</details>

#### 35. Calculate Bray Curtis and Jaccard dissimilarity (beta diversity)
* **beta_diversity.py** [options]
* See options @ http://qiime.org/scripts/beta_diversity.html

> NOTE: Pass -s option to see available metrics (beta_diversity.py -s)

Command line:

`beta_diversity.py -i <input_biom> -m <methods> -o <output_directory>`

> NOTE: Bray Curtis will give a warning message: this can be ignored https://github.com/biocore/qiime/issues/1983

Click details for cheats:

<details>

`beta_diversity.py -i otu_table_sorted10000.biom -m bray_curtis,binary_jaccard  -o bray_curtis__jaccard_beta/`

> * Creates a folder Apes/bray_curtis_beta/ with txt file containing dissimilarity matrix

</details>

#### 36. Create boxplots to compare distances between categories
* **make_distance_boxplots.py** [options]
* See options @ http://qiime.org/scripts/make_distance_boxplots.html

Command line:

`make_distance_boxplots.py -m <mapping_file> -o <output_directory> -d <distance_matrix> -f <category>`

Click details for cheats:
<details>

`make_distance_boxplots.py -m ../sample_map.txt -o distance_plots -d bray_curtis__jaccard_beta/bray_curtis_otu_table_sorted10000.txt -f "Description"`

</details>

#### 37. Calculate group significance
* **group_significance.py** [options]
* See options @ http://qiime.org/scripts/group_significance.html

Command line:

`group_significance.py -i <input_biom> -m <mapping_file> -c <category> -o <output_file>`

Click details for cheats:
<details>

`group_significance.py -i otu_table_sorted10000.biom -m sample_map.txt -c Description -o group_significance_description.txt`

</details>

#### 38. Calculate changes in differential abundance between species (Probably can not perform this step)

* **differential_abundance.py** [options]
* See options @ http://qiime.org/scripts/differential_abundance.html
* Need to use a non-rarified biom table (otu_table_taxa_otus_filtered.biom)
* Can only compare two categories at a time
* Will have to install some R packages - I don't think the computers will allow you to install but you can try!

Install **R** packages:

* Launch **R** in another terminal and run the command `source("http://bioconductor.org/biocLite.R"); biocLite("metagenomeSeq")`
	
Go back to your macqiime terminal and try to run the **differential_abundance.py** script to compare Human vs. non-Human

Command line:

`differential_abundance.py -i o <input_biom> -o <output_file> -m <mapping_file> -c <category> -x <subcategory1> -y <subcategory2>`

> NOTE: We will plot this data in R later. If you can't run the script its ok, we will provide you with the output file.

Click details for cheats:
<details>

`differential_abundance.py -i otu_table_taxa_otus_filtered.biom -o differential_abund_human_nonhuman.txt -m sample_map.txt -c Category -x Human -y non-Human`

* Creates a file **Apes/differential_abund_Homo_Pan.txt**

</details>


#### 39. Determine the core microbiome 
* **compute_core_microbiome.py** [options]
* See options @ http://qiime.org/scripts/compute_core_microbiome.html
* Determine the core microbiome for each species (i.e. Human, Chimp, Gorilla, Bonobo, Orang)

Command line:

`compute_core_microbiome.py -i <input_biom> --mapping_fp <mapping_file> --valid_states <samples_to_retain> -o <output_directory>`

* Creates a folder which contains a pdf showing the number of otus shared (**core_otu_size.pdf**) as well as a txt files containing the core otus at each percentile

Click details for cheats:
<details>

`compute_core_microbiome.py -i otu_table_sorted10000.biom --mapping_fp sample_map.txt --valid_states "Description:Human" -o core_microbiome_human`

`compute_core_microbiome.py -i otu_table_sorted10000.biom --mapping_fp sample_map.txt --valid_states "Description:Chimp" -o core_microbiome_chimp`

`compute_core_microbiome.py -i otu_table_sorted10000.biom --mapping_fp sample_map.txt --valid_states "Description:Orang" -o core_microbiome_Orang`

`compute_core_microbiome.py -i otu_table_sorted10000.biom --mapping_fp sample_map.txt --valid_states "Description:Gorilla" -o core_microbiome_gorilla`

`compute_core_microbiome.py -i otu_table_sorted10000.biom --mapping_fp sample_map.txt --valid_states "Description:Bonobo" -o core_microbiome_bonobo`

</details> 

#### 40. Make heat map of presence/absence 
* **make_otu_heatmap.py** [options]
* See options @ http://qiime.org/scripts/make_otu_heatmap.html


`make_otu_heatmap.py -i <input_biom> -m <mapping_file> -c <category> -t <tree> -o <output_file>`

* You can change colors or plot different taxa later (see options link above)

Click details for cheats:
<details>

`make_otu_heatmap.py -i otu_table_sorted10000.biom -m sample_map.txt -c Description -t final_rep_set10000.tre -o heatmap.pdf`

> * Creates a file **Apes/heatmap.pdf**

</details>

***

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










