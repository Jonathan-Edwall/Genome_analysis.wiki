# Assembly quality assessment
Due to time constraints I did not have time to rerun QUAST with correct parameters to compare it with a reference genome. Therefore the quality of the assembly is difficult to assess

<b> Update: I am feeling a bit overwhelmed right now, but apparently I succeeded with my quast using a reference, as can be seen by this commit from 3 weeks ago:  
https://github.com/Jonathan-Edwall/Genome_analysis/commit/df57ff36c02a8c7709ab44f2616d78ba72e3240d

This commit was wrongly named "Added output results from canu (with reference genome)".
However this does not help the fact that I couldn't do any assembly quality assesment in time </b>


# Differential expression analyses

## PCA
PCA is a way to find natural pattern in the dataset by visualizing major sources of variation in data. Similar samples are expected to be clustered together in a PCA plot.

![PCA_inter_species](https://github.com/Jonathan-Edwall/Genome_analysis/assets/92929542/161b92e2-32f4-488a-b7b1-8444581c5ada)  

<b> Figure showing between species PCA-plot <b/>  

Looking at the PCA-plot you can see  plot you can see how the arils from monthong are somewhat clustered together, while one of the arils from Musang king is in between the musang and monthong clusters. Judging by PC1 (which represents the direction of maximum variance in the data), it seems like the aforementioned samples is more close to the Monthong cluster, than to its own biological replicate.


![PCA_intra_species](https://github.com/Jonathan-Edwall/Genome_analysis/assets/92929542/18c0b17b-1a9b-4889-be61-6dd169f3713c)  

<b> Figure showing within species PCA-plot <b/>

Looking at the PCA-plot for the different tissues withing Musang king, you can see how leaf, root and stem tissues are clustered together. Leaf and root tissues stands out since their general gene expression levels across all the genes are strikingly similar. 
Fruit arils are somewhat clustered together, but its clear that there is a large variance in gene expression levels within this tissue type.

## Heatmap
A heatmap is a way to visualize the differences between the most differentially expressed genes.
In these plots, the 10 most differentially expressed genes between the samples have been collected both for the interspecies comparison, aswell as the intraspecies comparison.  These 10 most differentially expressed genes can be seen in the rows of the heatmaps and the columns represents the different samples. The colors of each cell in the heatmap indicates the expression levels, where the warmer a color is, the more the gene in question is expressed. 


<img width="815" alt="Heatmap_inter_species" src="https://github.com/Jonathan-Edwall/Genome_analysis/assets/92929542/ebcf3bf6-f11c-4a3e-a676-23420131bd69">  

<b> Figure showing between species heatmap <b/>  
From this heatmap you see that MO_aril_3 have similar  expression level as MU_aril 3 for all genes except for: 2 unknown genes and a gene belonging to ClpA ClpB family.
Looking more into the gene belonging to ClpA ClpB family, it shows to be consistently overexpressed for all of the Monthong samples, while it is underexpressed in the Musang king samples. 
Looking deeper into this gene you can from the functional annotation from eggnog-mapper see that this is a protein coded gene called “HSP101” or Heat shock protein 101. It is a chaperone, meaning that it that ensures that proteins gets folded into their native state. Since it’s a heat shock protein, it is a part of cellular respons to stress such as heat and helps to work against denaturation of proteins exposed to the heat. It is an ATP-dependent Clp protease ATP-binding subunit ClpB1 (K03695), meaning it involved in Longevity regulating pathway (ko04213) meaning it ‘s helps to reduce the aging process. Since fruit arils are involved in the reproduction process of plants by helping with the dispersal of  the organism’s seeds, this stress response is important for maintaining the reproduction capability of the species and therefore the survival of the species.
  


<img width="809" alt="heatmap_intra_species" src="https://github.com/Jonathan-Edwall/Genome_analysis/assets/92929542/7ad62c7b-8ec3-4eb5-893f-847afceb35e0">  

<b> Figure showing within species heatmap <b/>  

From the heatmap you can see striking similarities between leaf,root and stem tissue, while the 2 arils samples have extremely similar expression levels between eachother.
This could be interpreted as fruit arils being more unique in their differentiation and shows a ed than the other aforementioned tissues. 


## Volcano plot
From a volcano plot you can identify the most changed genes based on the statistical significance of the differences between the samples (p-value) and fold change. Each point is a gene & the higher up a point is on the y-axis the more significant the difference is (p-value decreases).
A positive x-value indicates upregulation, while negative x-value indicate downregulation

•	Y-axis is statistical significance (-log10 p-value)
•	X-axis is the fold change (log2 fold change)


![volcano_plot_inter_species](https://github.com/Jonathan-Edwall/Genome_analysis/assets/92929542/446c8cb9-75ac-4924-91cc-ca309e8ba873)  

<b> Figure showing between species Volcano plot <b/>

![volcano_plot_intra_species](https://github.com/Jonathan-Edwall/Genome_analysis/assets/92929542/2cff54e7-f8d1-435a-8a06-ead8d48714cd)  

<b> Figure showing within species Volcano plot <b/>

Comparing the volcano plot from between species and within species, you can see that the distribution is more scattered between species, which is what to be expected.
However from the within species plot it seems like the differences between samples are in general smaller, meaning that the expression levels between the tissues are relatively small. It could be because we have many housekeeping genes that have similar expression levels between the tissues.
