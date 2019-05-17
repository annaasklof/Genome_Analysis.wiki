## 01 Preprocessing: quality check
FASTQC was used to check the quality of the wgs data, raw RNA data and trimmed RNA data. 

## 02 Preprocessing: trimming
I used Trimmomatic to trim the raw RNA data. In Trimmomatic the parameters LEADING:17 TRAILING:17 was used. 

## 03 DNA assembly
In this step SOAPdenovo was used to assemble the genome. 

## 04 Assembly evaluation
MUMmer was used to make a plot comparing the assembled reference genome against my assembled genome. 

## 05 RNA assembly
Trinity was used for the RNA assembly. 

## 06 Assembly evaluation
The following command was used to count the number of genes in the assembled RNA: 
grep '>' Trinity.fasta | wc -l

## 07 Annotation

## 08 Differential expression analyses

## 09 Biological interpretation