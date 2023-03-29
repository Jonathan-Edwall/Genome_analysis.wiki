# Project plan
## Overview of the proejct
### Goals
### Type of sample
### Type of data



|Data source | Sample type | Sequence type|
| --- | ----------- | ----------- |
|DNA| Fruit stalk of durian | Pacbio long reads |
|DNA| Fruit stalk of durian | Illumina short reads |
|RNA| Fruit arils from Musan King, Monthong, and Puang Manee | Illumina short reads |
|RNA| Root,Stem and leaf from Musan King, Monthong, and Puang Manee | Illumina short reads |




## Which analyses/softwares
### Flowchart
![Project plan - Analysis   softwares](https://user-images.githubusercontent.com/92929542/228569829-583e3fcd-8a71-4a54-8b51-098397d8ed68.png)



## Time frame
|Analysis|Type|Software|Running time|
| --- | ----------- | ----------- | ----------- |
|Reads|preprocessing PacBio|Canu|≈17h(4 cores)|
|Assembly masking| | RepeatMasker|?|
|Mapping (Aligner)|DNA|BWA|≈1h(2cores)|
|Short read quality check|RNA |	FastQC|?|
|Short read trimming|RNA|Trimmomatic |	?|
|DNA assembly correction|Sam file& clean short reads| Pilon |≈30min|
|Assembly evaluation| |Quast|<15min(1core)|
|Functional annotation| |eggNOGmapper|?|
|Structural annotation|Eukaryotes|Braker	|≈ ?|
|RNA assembly |	IlluminaRNA |Trinity|≈5h30min(4cores)|
|Aligner (Mapping)|	EukaryoticRNA|	STAR|	≈15min(8cores)|
|Read counting|	|	HTseq2|	?|
|Differential expression analysis| |	Deseq2|?|

### Attention to checkpoints
| Checkpoint (begin this analysis step at this date) | Date| 
| --- | ----------- |
|Genome Assembly | 13/4|
|Annotation | 25/4|
|RNA mapping | 10/5|
|Oral presentation script handin | 16/5|
|Finalized Github repository of the project| 17/5|

### Plan for long running times

## Data management plan
### Example structure

![Data management plan](https://user-images.githubusercontent.com/92929542/228580691-24bb6518-3a61-4922-94b4-6acacb507009.png)

Where the data being used will be divided up like this:
![image](https://user-images.githubusercontent.com/92929542/228581674-aab4a98b-7d89-4c9a-99c5-a869baccb091.png)
Where the results will be divided up like this:
![image](https://user-images.githubusercontent.com/92929542/228581713-ce3b7025-1b63-410b-8500-1a62d1c2d4fc.png)



