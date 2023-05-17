# Project plan
## Overview of the project
The goal of the project will be to generate an draft de novo genome assembly of chromosome 10 for the tropical fruit Musang King which is a cultivar of Durian zibethinus.  

By using DNA Single-molecule sequencing (PacBio) and DNA short reads (Illumina), an assembly of the highly heterozygous durian chromsome 10 will be made, striving for chromosome-scale resolution. To perform structural annotation of the assembly, RNA data will also be used in form of a sampled transcriptome of Musang King.

On top of the genome assembly, transcriptomic analysis will be performed on 2 different cultivars within durian ziberthinus, aswell as on different tissues of musang king.
Interesting regulation patterns as well as biological pathways will be searched for using differential expression analysis, to try to find the distinguishing features of the two cultivars aswell as within Musang king
### Goals
### Type of sample and data
#### Genomic data:
|Run|Cultivar|Instrument|LibraryName|Sample Name|Tissue|
|:----|:----|:----|:----|:----|:----|
|SRR6058604|Musang King|Illumina HiSeq 2500|WGS_ILLUMINA_D1_MSK|MSK_D1|Fruit stalk|
|SRR6037732|Musang King|PacBio RS II|WGS_D1_MSK|MSK_D1|Fruit stalk|

#### Transcriptomic data:
|Run|Cultivar|Instrument|LibraryName|Sample Name|Tissue|
|:----|:----|:----|:----|:----|:----|
|SRR6156066|Monthong|Illumina HiSeq 2500|WTS_MT_ARIL2|MT_ARIL|Aril|
|SRR6156067|Monthong|Illumina HiSeq 2500|WTS_MT_ARIL3|MT_ARIL|Aril|
|SRR6156069|Monthong|Illumina HiSeq 2500|WTS_MT_ARIL1|MT_ARIL|Aril|
|SRR6040092|Musang King|Illumina HiSeq 2500|WTS_D1_MSK_LEAF|D1_MSK_LEAF|Leaf|
|SRR6040093|Musang King|Illumina HiSeq 2500|WTS_D1_MSK_ROOT|D1_MSK_ROOT|Root|
|SRR6040094|Musang King|Illumina HiSeq 2500|WTS_D1_MSK_ARIL2|D1_MSK_ARIL|Aril|
|SRR6040095|Musang King|Illumina HiSeq 2500|WTS_D1_MSK_ARIL1|D1_MSK_ARIL|Aril|
|SRR6040096|Musang King|Illumina HiSeq 2500|WTS_D1_MSK_STEM|D1_MSK_STEM|Stem|
|SRR6040097|Musang King|Illumina HiSeq 2500|WTS_D1_MSK_ARIL3|D1_MSK_ARIL|Aril|






## Which analyses/softwares
### Flowchart


![Project plan - Analysis   softwares](https://github.com/Jonathan-Edwall/Genome_analysis/assets/92929542/c6010c0f-3ef9-4db1-8a95-122e17600dcf)


## Time frame
|Analysis|Type|Software|Estimated running time|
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
Structure:
![image](https://github.com/Jonathan-Edwall/Genome_analysis/assets/92929542/8af920bd-453e-4383-ab88-0f9cd3bdec7b)


![Data management plan](https://user-images.githubusercontent.com/92929542/228580691-24bb6518-3a61-4922-94b4-6acacb507009.png)

Where the data is being divided up like this:
![image](https://github.com/Jonathan-Edwall/Genome_analysis/assets/92929542/9e7d7b95-b3bc-4e2a-b3fb-f8209c01692f)
Where the results is being divided up like this:
![image](https://github.com/Jonathan-Edwall/Genome_analysis/assets/92929542/bc4b2c71-4005-426e-aee9-f1b88e6413f4)



