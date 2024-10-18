Welcome to the MicrobotryumOnDianthus wiki!
Codes used for the study of Microbotryum infecting Dianthus

Most of the codes are to produced the following plots : 
- Rideogram
- Circos
- dS
They are customed codes using already available packages, and were shared to facilitate replicability and display one possible application.
However, they do not add anything new.

**1) Rideogram**

**--------------**

Codes are numbered according to the order they should be ran.
They have explicit names.

One folder exists for each species, which inside the following codes :

- **0.make_synteny_file_keep_one_copy_all_contig.py**

This code takes as an argument the species name and mating type.

The input files are the output from orthofinder and bedfiles for both genomes that are being compared.


- **0.make_synteny_file_keep_one_copy_A1-A2.py**

Same as above but for both mating type for a same species


- **01.make_synteny_plot_A1.R**

R code to plot the Rideogram for the identified mating type chromosomes, for the mating type A1.

same applies for A2


- **02.All_genome_A1.R**

R code to plot the Rideogram for the whole genome (all contigs)


- **03.make_karyotype_A1.R**

R code to plot the karyotype with different elements on it using bedfiles.


**2) dS**

**--------------**


**./pipeline**

**---------------**

Contains a standalone pipeline to run the dS calculation, see the Readme.txt within this folder


**./plot**

**--------**

**- 0.make_file_for_plotting.R**

Using R, a custom code to produce the input file for the dSplots. This code has to be heavily customized for personal use, but is there as an example.


**- 01.dS_plot_strata_with_rank.R**

Using the previously produced input files, generates the dS plot ready for publication

**- 02.dS_plot_strata_with_rank_withboxplot.R**

Same but with boxplot of the dS per stratum

**-03.plot_strata_current_order.R**

Makes the dS plot but along the current order instead of the ancestral order.

**3) circos**

**-------------**

**- 0.make_synteny_file_keep_one_copie.py**

This code takes as an argument the species name and mating type.

The input files are the output from orthofinder and bedfiles for both genomes that are being compared.

The output file will be used to generate the circos

**- 2.make_circos_strata_panel.R**

Using the circlize package, makes a custom circos plot with as input the file produced by the previous code and bedfiles containing the different features that we wanted to plot.

**./A1vsA2**

Same codes but specifically for comparing both mating types in the same species

**4) changepoint**

**---------------**

R code that produces the changepoint for the dS to confirm the existence of new strata.

**5) TP**

**------**

**-0.pipeline.sh**

pipeline to make the genes trees, used the codes within the folder ./codes

**- 1.remove_stop_codon_NEW.sh**

removes stop codon from the alignments

**- 2a.make_code_to_group_trees.py**

Using a python code, write a bash code to group the trees

**- 2b.launch_move_trees.sh**

the bash code produced above

**-3.Awk_command_parse_genetrees.sh**

Custom awk line to parse gene trees and classify them into transpecific polymorphism or species trees.

This code is not reusable for other species tree topology, it was shared as an example.

**-4.make_barplot.R**

R code to plot the proportions of each category of trees in each stratum

**6) telomeres**

**--------------**

**-detect_motif-M-sup-1065.py**

python code to detect the specific motif for telomeres within each genome

**-plot_all_motifs.R**

makes a plot with the occurrences of the motifs along the genome

**5) TE**

**-----**

**-MycroODianthusTE_V3.R**

code used to classify the TE and make the plot