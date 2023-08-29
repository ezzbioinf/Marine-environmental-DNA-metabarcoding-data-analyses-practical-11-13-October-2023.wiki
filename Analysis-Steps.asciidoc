📍️WORKFLOW WITH USEARCH

➡️#Merge the paired ends (merge the paired ends with fastq_mergepairs)

usearch -fastq_mergepairs *R1* -fastq_maxdiffs 20 -fastqout merged.fq -threads 4

➡️#Remove primers

usearch -fastx_truncate merged.fq -stripleft 19 -stripright 20 \
 -fastqout stripped.fq

➡️#Quality filter

usearch -fastq_filter stripped.fq -fastq_maxee 1.0 \
  -fastaout filtered.fa -relabel Filt

➡️# Dereplication (unique), Find unique read sequences and abundances

usearch -fastx_uniques filtered.fa -sizeout -relabel Uniq -fastaout uniques.fa

➡️#Clustering algorithm in two main steps.

➡️# Make 97% OTUs and filter chimeras

usearch -cluster_otus uniques.fa -otus otus.fa -relabel Otu

➡️# Denoise: predict biological sequences and filter chimeras.

usearch -unoise3 uniques.fa -zotus zotus.fa

✳️#OTU Table

usearch -otutab merged.fq -zotus zotus.fa -otutabout otutab_raw.txt

🧬️#Open the advanced home page of MiFish BLAST and Blastn of NCBI to hit the database of eDNA metabarcoding 12s rDNA

http://mitofish.aori.u-tokyo.ac.jp/blast/advanced/
https://blast.ncbi.nlm.nih.gov/Blast.cgi?PROGRAM=blastn&PAGE_TYPE=BlastSearch&LINK_LOC=blasthome

---------------------------------------------------------------------------------------------------
📍️Create a custom database from a multi-FASTA file of sequences 

➡️#Download Mitogenomes 
http://mitofish.aori.u-tokyo.ac.jp/download/
Hint you should download the DB of complete + partial mtDNA sequence file (mito-all)

➡️#makeblastdb
makeblastdb -in mito-all -dbtype nucl -input_type fasta -out SerRivdb
🧬️#Blast gene to mitogenome
blastn -db SerRivdb -query zotus.fa -out blastout.txt
---------------------------------------------------------------------------------------------------

📍️WORKFLOW WITH MiFish Pipeline
➡️#Get the files from SRA database of NCBI
  fastq-dump --split-3 DRR126155
➡️#Open the URL of mitofish
http://mitofish.aori.u-tokyo.ac.jp/mifish/
➡️#Compressed Illumina paired-end/single-end FASTQ
Then rename the two pairs of DRR126155 to S73_L001_R1_001.fastq.gz| S73_L001_R2_001.fastq.gz
➡️#Drag and drop (or browse) your files , according to the Mifish pipeline we should  make sure that the names are different among samples. You can upload up to 40 files in a single run. 
➡️#Clustering of identical sequences, BLASTN searches are performed against the reference fish sequence database (MiFish Ref. DB.)
🧬️#Submit and Analyze.