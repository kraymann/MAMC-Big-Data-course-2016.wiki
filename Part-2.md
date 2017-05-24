
## Qiime workflow
***

### Part 2: Analyzing an empirical dataset

#### Download **Apes/** folder from Google drives, unzip it, and put it on the Desktop: https://drive.google.com/open?id=0B3bFCUMfGu-ldU8wekJVNXQyNEk

#### Download **R_scripts/** folder from Google drives, unzip it, and put it on the Desktop: https://drive.google.com/open?id=0B3bFCUMfGu-lVF9MNmZEcTRjaDA

Now we will analyze a real dataset of the gut microbiomes of humans, chimps, bonobos, gorillas, and orangutans based on the V4 region of 16S rDNA

* Because this dataset it much larger we have provided you with files following OTU picking in **Part 1: Step 11**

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


#### 1. Summarize the biom table to get information about the samples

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

#### 2. Remove any sequences coming from contamination (i.e. mitochondrial or chloroplasts) as well as any unassigned reads
* **filter_taxa_from_otu_table.py** [options]
* See options @ http://qiime.org/scripts/filter_taxa_from_otu_table.html

> **NOTE: Silva database has different format for naming taxa than the Qiime default (example: D_0__Bacteria;D_1__Proteobacteria;D_2__Alphaproteobacteria;D_3__Rickettsiales;D_4__Mitochondria)**

Command line: 

`filter_taxa_from_otu_table.py -i <input_biom> -o <output_biom> -n <comma,separated,list,of,taxa,to,discard>`

Cheat:
<details>

`filter_taxa_from_otu_table.py -i otu_table.biom -o otu_table_taxa_filtered.biom -n Unassigned,D_2__Chloroplast,D_4__Mitochondria`

* Produces a new biom table **Apes/otu_table_taxa_filtered.biom**

</details>


#### 3. Summarize the filtered biom file

Command line:

`biom summarize-table -i <input_biom_file> -o <output_txt_file>`

Click details for cheats:
<details>

`biom summarize-table -i otu_table_taxa_filtered.biom -o otu_table_taxa_filtered_sum.txt`

</details>
*

Open the original and the new summarized biom text files and compare them
* You should see a difference in number of observations and the total counts

#### 4. Remove low abundance sequences (avoid sequencing errors)
* **filter_otus_from_otu_table.py** [options]  
* See options @ http://qiime.org/scripts/filter_otus_from_otu_table.html

Command line:

`filter_otus_from_otu_table.py -i <input_biom> -n <#> -o <output_biom>`

* Produces a new filtered biom table

Click details for cheats:

<details>

`filter_otus_from_otu_table.py -i otu_table_taxa_filtered.biom -n 10 -o otu_table_taxa_otus_filtered.biom`

</details>


#### 5. **Summarize the filtered biom table**

Command line:

`biom summarize-table -i <input_biom_file> -o <output_txt_file>`

Click details for cheats:

<details>

`biom summarize-table -i otu_table_taxa_otus_filtered.biom -o otu_table_taxa_otus_filtered_sum.txt`

</details>
*

Open the original and the new summarized biom text files and compare them
* You should see a difference in number of observations and the total counts

#### 6. Rarefy the samples to multiple read depths (runtime ~ 2min)
* **multiple_rarefactions.py** [options]
* See options @ http://qiime.org/scripts/multiple_rarefactions.html

Command Line:

`multiple_rarefactions.py -i <input_biom> -m <#> -x <#> -s <#> -n <#> -o <output_directory>`

Click details for cheats:
<details>

`multiple_rarefactions.py -i otu_table_taxa_otus_filtered.biom -m 0 -x 20000 -s 1000 -n 5 -o rare_0-20000/`

> * Creates a folder Apes/rare_0_20000/ with all the rarefied steps

</details>


#### 7. Calculate alpha diversity metrics on multiple rarefactions (runtime ~ 2min)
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


#### 8. Collate alpha diversity files
* **collate_alpha.py** [options]
* See options @ http://qiime.org/scripts/collate_alpha.html

Command Line

`collate_alpha.py -i <input_directory> -o <output_directory>`

Click details for cheats:
<details>

`collate_alpha.py -i alpha_rare/ -o alpha_collated/`

> * Creates a folder Apes/alpha_collated/ with all the alpha diversity metrics collated

</details>


#### 9. Make rarefaction plots to determine final read depth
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

#### 10. Rarefy to specified read depth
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

#### 11. Summarize the rarefied biom table

Command line:

`biom summarize-table -i <input_biom> -o <output_biom>`

Click details for cheats:

<details>

`biom summarize-table -i otu_table_even10000.biom -o otu_table_even10000_sum.txt`

> * Open summarized biom file Apes/otu_table_even10000_sum.txt (all samples should have 10,000 reads)

</details>

#### 12. Sort OTU table and add taxonomic data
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

#### 13. Convert biom file to tabular format

This step creates a tabular OTU table that can be used in other programs

* Get info @ http://biom-format.org/documentation/biom_conversion.html

Command lines:

`biom convert -i <input_biom> -o <output_biom> --to-tsv --table-type="OTU table"`

Click details for cheats:

<details>

`biom convert -i otu_table_sorted10000.biom -o otu_table_sorted10000.txt --to-tsv --table-type="OTU table"`

> * Creates a file called Apes/otu_table_sorted10000.txt (tabular txt file)

</details>


#### 14. Calculate alpha diversity at final read depth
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

#### 15. Determine the representation of taxonomic groups within each sample
* **summarize_taxa.py** [options]
* See options @ http://qiime.org/scripts/summarize_taxa.html

Command line:

`summarize_taxa.py -i <input_biom> -o <output_directory>`

Click details for cheats:
<details>

`summarize_taxa.py -i otu_table_sorted10000.biom -o taxa_summary`

> * Creates a folder **Apes/taxa_summary/** with contains a txt and biom file for the taxonomic levels (phylum, class, order, family, genus)

</details>



#### Re-download **Apes/** folder from Google drives: https://drive.google.com/open?id=0B3bFCUMfGu-lbWlyUTZva1VtSGc (should contain all the things you completed yesterday) 

#### Re-download R_scripts/ folder from Google drives: https://drive.google.com/open?id=0B3bFCUMfGu-lcHE0ZGFyT1QtQm8 (should contain all the things you completed yesterday)




#### 16. Plot taxa summary at various phylogenetic levels (bar & area graphs)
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


#### 17. Plot taxa summary by species at various phylogenetic levels
* **summarize_taxa_through_plots.py** [options]
* See options @ http://qiime.org/scripts/summarize_taxa_through_plots.html

Command line:

`summarize_taxa_through_plots.py -o <output_directory> -i <input_biom> -m <mapping_file> -c <category>`

Click details for cheats:
<details>

`summarize_taxa_through_plots.py -o taxa_summary_by_species -i otu_table_sorted10000.biom -m sample_map.txt -c Description`

> * Creates a folder **Apes/taxa_summary_by_species/** with html files (bar and area) plus folders containing pngs, raw data, etc.

</details>


#### 18. Make new representative sequence fasta file from the filtered & rarified biom table
* **filter_fasta.py** [options]
* See options @ http://qiime.org/scripts/filter_fasta.html

Command line:

`filter_fasta.py -f <rep_set_fasta> -b <sorted_biom> -o <output_fasta>`

Click details for cheats:
<details>

filter_fasta.py -f rep_set.fna -b otu_table_sorted10000.biom -o final_rep_set10000.fna

> * Creates a new fasta file with representative sequences Apes/ final_rep_set10000.fna

</details>


#### 19. Align representative sequences from **Step 29** (runtime ~5-10 minutes)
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


#### 20. Make phylogenetic tree with representative sequences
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

#### 21. Perform Unifrac principle components analysis (PCoA)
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


#### 22. Make 2D PCoA plots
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

#### 23. Build a UPGMA tree comparing samples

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

#### 24. Calculate Bray Curtis and Jaccard dissimilarity (beta diversity)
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

#### 25. Create boxplots to compare distances between categories
* **make_distance_boxplots.py** [options]
* See options @ http://qiime.org/scripts/make_distance_boxplots.html

Command line:

`make_distance_boxplots.py -m <mapping_file> -o <output_directory> -d <distance_matrix> -f <category>`

Click details for cheats:
<details>

`make_distance_boxplots.py -m ../sample_map.txt -o distance_plots -d bray_curtis__jaccard_beta/bray_curtis_otu_table_sorted10000.txt -f "Description"`

</details>

#### 26. Calculate group significance
* **group_significance.py** [options]
* See options @ http://qiime.org/scripts/group_significance.html

Command line:

`group_significance.py -i <input_biom> -m <mapping_file> -c <category> -o <output_file>`

Click details for cheats:
<details>

`group_significance.py -i otu_table_sorted10000.biom -m sample_map.txt -c Description -o group_significance_description.txt`

</details>

#### 27. Calculate changes in differential abundance between species (Probably can not perform this step)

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


#### 28. Determine the core microbiome 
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

#### 29. Make heat map of presence/absence 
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


Download: https://drive.google.com/open?id=0B3bFCUMfGu-lOEpNNENtRzBubkk

and 

https://drive.google.com/open?id=0B3bFCUMfGu-lM1p1cWowMU9ycUE
