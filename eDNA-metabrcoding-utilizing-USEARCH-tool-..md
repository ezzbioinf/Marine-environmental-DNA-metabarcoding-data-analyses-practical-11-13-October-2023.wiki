❇️The steps of the metagenomic analysis depend on USEARCH program ,USEARCH is a popular package for metabarcoding analyses developed by Robert Edgar,PhD
❇️The steps of the analysis and setup of the pipeline are organized and prepared by Mohammed Hassan , PhD of bioinformatics - Lab supervisior of molecular ecology lab of LAKES & FISH RESOURCES PROTECTION & DEVELOPMENT AGENCY (LFRPDA)
---------------------------------------------------------------------------------------------------
⬇️A)Setup the tools and get the SRR* eDNA files
# Installing fastq-dump & parallel:
sudo apt-get update
sudo apt-get -y install sra-toolkit
sudo apt install parallel
-------------------------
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
