####################################################################################################
❇️The steps of the metagenomic analysis depend on USEARCH program ,USEARCH is a popular package for metabarcoding analyses developed by Robert Edgar.
❇️The steps of the analysis and setup of the pipeline are prepared by Mohammed Hassan , PhD of bioinformatics - Lab supervisior of molecular ecology lab of LAKES & FISH RESOURCES PROTECTION & DEVELOPMENT AGENCY (LFRPDA).
####################################################################################################
**Setup program under Ubuntu O.S**
⬇️A)Setup the tools and get the SRR* eDNA files
# Installing fastq-dump & parallel:
sudo apt-get update
sudo apt-get -y install sra-toolkit
sudo apt install parallel
# Getting the SRR* eDNA files from SRA system, multiple fastq files using fastq-dump:
fastq-dump --split-3 DRR126155
parallel -j 3 fastq-dump --split-3 {} ::: SRR24079137 SRR24079143 SRR24079151 
parallel -j 3 fastq-dump --split-3 {} ::: 
-------------------------
⬇️B)Setup the fastqc tool
#Install fastqc quality control for high throughput sequence data:
sudo apt-get update
sudo apt-get install fastqc
-------------------------
⬇️C)Setup Trim Galore is a wrapper around Cutadapt and FastQC to consistently apply adapter and quality trimming to FastQ files
#Install Cutadapt 
sudo apt update
sudo apt install cutadapt
#Install fastqc
sudo apt update
sudo apt -y install fastqc
# Check that cutadapt is installed
cutadapt --version
# Check that FastQC is installed
fastqc -v
# Install Trim Galore
curl -fsSL https://github.com/FelixKrueger/TrimGalore/archive/0.6.10.tar.gz -o trim_galore.tar.gz
tar xvzf trim_galore.tar.gz
# Run Trim Galore
~/TrimGalore-0.6.10/trim_galore
-------------------------
⬇️D) Setup usearch Ver. 10.0
http://www.drive5.com/downloads/usearch10.0.240_i86linux32.gz
#Rename file
mv usearch11.0.667_i86linux32.gz usearch
#Move files to /usr/local/bin/  (Ubuntu/Linux)
# set executable permissions
chmod a+x usearch
# move files to /usr/local/bin/
sudo mv usearch /usr/local/bin/
-------------------------
⬇️E) Install blastn under Ubuntu
sudo apt-get install ncbi-blast+


****USEARCH PIPELINE ANALYSIS****

📍️WORKFLOW WITH USEARCH
➡️#Merge the paired ends, merge the paired ends with fastq_mergepairs.
usearch -fastq_mergepairs *R1* -fastq_maxdiffs 20 -fastqout merged.fq -threads 4
➡️#Remove primers.
usearch -fastx_truncate merged.fq -stripleft 19 -stripright 20 \
  -fastqout stripped.fq
➡️#Quality filter.
$usearch -fastq_filter stripped.fq -fastq_maxee 1.0 \
  -fastaout filtered.fa -relabel Filt
➡️# Dereplication (unique), Find unique read sequences and abundances. 
usearch -fastx_uniques filtered.fa -sizeout -relabel Uniq -fastaout uniques.fa
➡️#Clustering algorithm in two main steps.
➡️# Make 97% OTUs and filter chimeras.
usearch -cluster_otus uniques.fa -otus otus.fa -relabel Otu
➡️# Denoise: predict biological sequences and filter chimeras.
usearch -unoise3 uniques.fa -zotus zotus.fa
✳️#OTU Table.
usearch -otutab merged.fq -zotus zotus.fa -otutabout otutab_raw.txt
🧬️#Open the advanced home page of MiFish BLAST and Blastn of NCBI
http://mitofish.aori.u-tokyo.ac.jp/blast/advanced/
https://blast.ncbi.nlm.nih.gov/Blast.cgi?PROGRAM=blastn&PAGE_TYPE=BlastSearch&LINK_LOC=blasthome
---------------------------------------------------------------------------------------------------
📍️Create a custom database from a multi-FASTA file of sequences 
➡️#Download Mitogenomes 
http://mitofish.aori.u-tokyo.ac.jp/download/
  #Hint you should download the DB of complete + partial mtDNA sequence file (mito-all)
➡️#makeblastdb
makeblastdb -in mito-all -dbtype nucl -input_type fasta -out SerRivdb
🧬️#Blast gene to mitogenome
blastn -db SerRivdb -query zotus.fa -out blastout.txt
---------------------------------------------------------------------------------------------------
📍️WORKFLOW WITH MiFish Pipeline
➡️#http://mitofish.aori.u-tokyo.ac.jp/mifish/
➡️#Compressed Illumina paired-end/single-end FASTQ
➡️# fastq-dump --split-3 DRR126155
    Then rename the two pairs of DRR126155 to S73_L001_R1_001.fastq.gz| S73_L001_R2_001.fastq.gz
➡️#Drag and drop (or browse) your files , according to the Mifish pipeline we should  make sure that the names are different among samples. You can upload up to 40 files in a single run. 
➡️# clustering of identical sequences, BLASTN searches are performed against the reference fish sequence database (MiFish Ref. DB.)
🧬️#Submit and Analyze.
