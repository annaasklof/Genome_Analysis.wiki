# Project plan

**Aim of the project**

In this project I will characterize the genetic differences that underlie divergence in bat forelimb and hindlimb development. The project is based on the paper "Transcriptomic and epigenomic characterization of the developing bat wing" by Eckalbar et al (2016). Some of the results in the paper will be replicated but different software then used in the paper might be used to do so. 

**Analyses and time frame**


**Data and organization**

A subset of the bat-genome will be used since the whole genome is to big to run analyses in realistic time. 

_Metadata:_  Metadata will be save in excel sheet. It is important to keep these structured to avoid parsing errors.

_Data:_ The data will be saved in text files as .tsv (tab-separated values) or .csv (comma-separated values). Big data files should be compressed. 

_Code:_ The code will be kept in a repository with version control (GitHub). Small data files, such as final results, figures and text can also be included in your repository, but never big data files. 

_File naming:_ Unique and informative names will be used. The read files with which I will be working are named as their SRA accessions. Keep the raw data with the original names and use symbolic links that create shortcut to the original files but that have different names.

_Folder naming:_  Folders will be numerically organized in order to keep track of their order. 