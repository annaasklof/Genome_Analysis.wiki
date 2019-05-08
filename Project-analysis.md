## 01 Preprocessing: quality check
FASTQC was used to check the quality of the wgs data, raw RNA data and trimmed RNA data. 

## 02 Preprocessing: trimming
I used Trimmomatic to trim the raw RNA data. In Trimmomatic the parameters LEADING:17 TRAILING:17 was used. 

## 03 DNA assembly
In this step SOAPdenovo was used to assemble the genome. GapCloser was then used to fill the gaps in the assembly. 

## 04 Assembly evaluation

## 05 RNA assembly
Trinity was used for the RNA assembly. 

## 06 Assembly evaluation
