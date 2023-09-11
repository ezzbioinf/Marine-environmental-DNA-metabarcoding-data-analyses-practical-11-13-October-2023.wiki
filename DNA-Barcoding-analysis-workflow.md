## 1.4. BARCODE OF LIFE DATA SYSTEM
- This tutorial can be downloaded from [HERE](https://docs.google.com/document/d/1C2wqFts_3CHlw_2CiiQBmqD8P-OlgSu-/edit?usp=sharing&ouid=109263389935662518950&rtpof=true&sd=true).

1.4.1 Retrieving and BIN Database

1.4.2 Taxonomy 

1.4.3 Barcode Gap Summary

1.4.4 Automatic barcode gap discovery
 
**1.4.1 Retrieving and BIN Database** 

A. Open the link http://www.boldsystems.org/

B. Create a new user name as a created one shown in Figure 1.
 
![alt text](https://github.com/ezzbioinf/Marine-environmental-DNA-metabarcoding-data-analyses-practical-11-13-October-2023/blob/master/Images/Fig1.jpg?raw=true)

Fig 1. The BOLD SYSTEMS account

C. Search through the PUBLIC DATA PORTAL - RECORD LIST, http://www.boldsystems.org/index.php/Public_SearchTerms# 

![alt text](https://github.com/ezzbioinf/Marine-environmental-DNA-metabarcoding-data-analyses-practical-11-13-October-2023/blob/master/Images/list.jpg?raw=true)

D. Add the species ………. , select database BINS and press search 

E. Select the first retrieved record, BOLD:...............

**1.4.2 Taxonomy**

F. Select Genus records then view records in Figure 2.


![alt text](https://github.com/ezzbioinf/Marine-environmental-DNA-metabarcoding-data-analyses-practical-11-13-October-2023/blob/master/Images/Fig2.jpg?raw=true)


Select all the ………… records as shown in Figure 3.

![alt text](https://github.com/ezzbioinf/Marine-environmental-DNA-metabarcoding-data-analyses-practical-11-13-October-2023/blob/master/Images/Fig3.jpg?raw=true)

**1.4.3 Barcode Gap Summary**

G. Utilize the analysis panel to understand the DNA barcoding gaps 

…………………………………………………………………………………………………………….
…………………………………………………………………………………………………………….
…………………………………………………………………………………………………………….
……………………………………………………………………………………………………………
…………………………………………………………………………………………………………….
…………………………………………………………………………………………………………….
…………………………………………………………………………………………………………….
……………………………………………………………………………………………………………
…………………………………………………………………………………………………………….
…………………………………………………………………………………………………………….
…………………………………………………………………………………………………………….
…………………………………………………………………………………………………………….
…………………………………………………………………………………………………………….
…………………………………………………………………………………………………………….
…………………………………………………………………………………………………………….
……………………………………………………………………………………………………………
……………………………………………………………………………………………………………..
…………………………………………………………………………………………………………….
…………………………………………………………………………………………………………….
……………………………………………………………………………………………………………
…………………………………………………………………………………………………………….
…………………………………………………………………………………………………………….
…………………………………………………………………………………………………………….
……………………………………………………………………………………………………………
…………………………………………………………………………………………………………….
…………………………………………………………………………………………………………….
…………………………………………………………………………………………………………….
……………………………………………………………………………………………………………
…………………………………………………………………………………………………………….
…………………………………………………………………………………………………………….
…………………………………………………………………………………………………………….
………………………………………………………………………………………………………………



## 1.5. Check for uniqueness and quality of DNA barcoding sequences
- This tutorial can be downloaded from [HERE](https://docs.google.com/document/d/1zQNnZqHRC-87G98p5_uBgJYJsHu4f0H3/edit?usp=sharing&ouid=118071744945043991626&rtpof=true&sd=true).

“Before starting the process of the quality control for the AB1 file we should navigate the Genbank report for registered Cymothiodae species and extract the primer information via the link “[Elthusa vulgaris mitochondrial COI gene for cytochrome c oxidase subunit - Nucleotide - NCBI (nih.gov)](https://www.ncbi.nlm.nih.gov/nucleotide/LC138010.1?report=genbank&log$=nuclalign&blast_rank=1&RID=F4K42Y1E013)


**1.5.1 Check for uniqueness and quality of DNA barcoding sequences & 1.5.2 Learning to handle the Sequences and utilizing tools of quality control:**

A. Create folder AFGP on the desktop and download the AB1 file (4-F_C10_03.ab1) to AFGP folder

B. Open the Seqtrace program (seqtrace.exe)  and create a new project then upload the AB1 file

C. Add trace file to the project file 

D. View the selected trace files

E. Check the score quality for the sequenced file and analyze the type of the error on the chromatogram curve.

The Most Highest scores 👍………………………………………………………………………………………          
The Most Lowest scores  👎………………………………………………………………………………………

Noisy distribution locations: 


…………………………………………………………………………………………………………………………………………………………………………………………………………………………………………….
………………………………………………………………………………………………………………………………………………………………………………………………………………………………………………
………………………………………………………………………………………………………………………………………………………………………………………………………………………………………………    


F. What is the information of the AB1 file?
Dye signal strength ? 

……………………………………………………………………………………………………………………………………………………………………………………………………………………………………………………
……………………………………………………………………………………………………………………………………………………………………………………………………………………………………………………

**1.5.3 The most common sequence editing problems:**

G. Open the setting of the Trace settings and add the forward and reverse primers 

H. Where is the location of the reverse primer TAAACTTCAGGGTGACCAAAAAATCA ?

……………………………………………………………………………………………………………………………….………………………………………………………………………………………………………………

I. Save the working sequence to the project 

J. Open the project setting and adjust the sequence trimming option as shown in the below figures (Fig 1. Fig 2. and Fig 3.)

![alt text](https://github.com/ezzbioinf/Marine-environmental-DNA-metabarcoding-data-analyses-practical-11-13-October-2023/blob/master/Images/Fig4.jpg?raw=true)

Fig 1. View and change the settings of the current project							

![alt text](https://github.com/ezzbioinf/Marine-environmental-DNA-metabarcoding-data-analyses-practical-11-13-October-2023/blob/master/Images/Fig5.jpg?raw=true)

Fig. 2. The Trace settings for primer sequences                      

![alt text](https://github.com/ezzbioinf/Marine-environmental-DNA-metabarcoding-data-analyses-practical-11-13-October-2023/blob/master/Images/Fig6.jpg?raw=true)

Fig. 3. The  sequence processing

k.  From Edit menu in the trace view recalculating the working seq after sequence  trimming  

l.  What is the length of the working sequence and trace sequence ?   

………………………………………………………………………………………………………………………………………………

M. Save the working sequence (Query Sequence) then Hit the nt DB of NCBI via the following link Nucleotide BLAST: Search nucleotide databases using a nucleotide query (nih.gov) by the saved working sequence

N. Specify the Organism database,  Cymothoidae (taxid:142082)

O. Optimize the program to  highly similar sequences (megablast)

P. Press Blast and define the status of the completeness of the gene 
………………………………………………………………………………………………………………………………………………………

   **1.5.4 GenBank Submission Troubleshooting: Coding Region Annotation:**


Q. Alignment view and select the CDS features 
What is the meaning of the following annotations ?
```
gene            45..>652       
                /gene="COI"
CDS             45..>652
                /gene="COI"
                /codon_start=1
                /transl_table=5
```

## 1.6. Phylogenetic Analysis 

A. Select taxonomy then select the organism report

B. Depending on organism report and e-value download the selected file 

C. Add the query sequence to fasta file (seqdump.txt) which downloaded via Blast result in the tab of the description

D. Run the Jal view application 

E. From input file menu  upload the fasta file (seqdump.txt)

F. From web services menu select the alignment sub-menu to run Mafft algorithm (default setting) to build multiple sequence alignment

G. From menu calculate, calculate Tree then select Neighbour Joining algorithm

H. Which clusters on the tree are closely related to each other?
…………………………………………………………………………………………………………………………………….
I. From file menu save as PNG image extension to the hard disk

J. Save the aligned sequence which produced from step F. which related to Mafft program file then sub-menu output to text box (select Clustal format)

K. Open MEGA application then convert Clustal format to mega format 

L. Open the file session for mega extension 

![alt text](https://github.com/ezzbioinf/Marine-environmental-DNA-metabarcoding-data-analyses-practical-11-13-October-2023/blob/master/Images/Fig7.jpg?raw=true)

M. Select the sequence Data Explorer

![alt text](https://github.com/ezzbioinf/Marine-environmental-DNA-metabarcoding-data-analyses-practical-11-13-October-2023/blob/master/Images/Fig8.jpg?raw=true)

N. Construct phylogeny - Neighbour Joining and select Bootstrap  

![alt text](https://github.com/ezzbioinf/Marine-environmental-DNA-metabarcoding-data-analyses-practical-11-13-October-2023/blob/master/Images/Fig9.jpg?raw=true)

o. Display subtree to format the branches
P. Comparison of phylogenetic tree construction methods MP and Nj?
……………………………………………………………………………………………………………………………………
……………………………………………………………………………………………………………………………………
……………………………………………………………………………………………………………………………………
……………………………………………………………………………………………………………………………………
……………………………………………………………………………………………………………………………………


Q. 1.4.4 Automatic barcode gap discovery

A. Open the following hyperlink, https://www.ncbi.nlm.nih.gov/nuccore/LC138010.1 for a specific organism
 
B. From the sidebar of the GenBank report press run BLAST 

C. From the Blast n report select the first 6 sequences as shown in (Fig 1.0)

D. Saving the aligned retrieved sequences as shown in (Fig 2.0)

![](https://github.com/ezzbioinf/Marine-environmental-DNA-metabarcoding-data-analyses-practical-11-13-October-2023/blob/fdf90e113f48dcc0a87e74bf230934284399cac5/Images/Screenshot%20from%202023-09-11%2013-16-09.png)

Fig.1 The First 6 sequences had been selected according to E-VALUE

![](https://github.com/ezzbioinf/Marine-environmental-DNA-metabarcoding-data-analyses-practical-11-13-October-2023/blob/7361464b9e503902b859aeb4410ae991e90d9014/Images/Screenshot%20from%202023-09-11%2013-21-44.png)

Fig. 2.0 shown how to download the aligned sequences



E. Upload the Fasta file to MAFFT server to make multiple sequence alignment.

F. Select the strategy of alignment G-INS-1 (Slow; progressive method with an accurate guide tree) then submit.

G. Download the fasta result from the header output of the MAFFT report as shown in Fig. 3.0 and Fig. 4.0


![](https://github.com/ezzbioinf/Marine-environmental-DNA-metabarcoding-data-analyses-practical-11-13-October-2023/blob/7361464b9e503902b859aeb4410ae991e90d9014/Images/Screenshot%20from%202023-09-11%2013-44-38.png)

Fig 3.0 Selecting FASTA format header

![](https://github.com/ezzbioinf/Marine-environmental-DNA-metabarcoding-data-analyses-practical-11-13-October-2023/blob/7361464b9e503902b859aeb4410ae991e90d9014/Images/Screenshot%20from%202023-09-11%2013-21-44.png)

Fig 4.0 Saving the file

H. Open the  following hyperlink, https://bioinfo.mnhn.fr/abi/public/asap/asapweb.html to discover the barcode gap.

I. Upload the sequences of sequences which will be downloaded into your download folder (seqdump.txt).

J. Select the substitution model as Jukes-Cantor. 

K. Press the Go button to discover the gap barcoding.

L. What are the best partitions found by ASAP (Assemble Species by Automatic Partitioning)?

………………………………………………………………………………………………………………………..
………………………………………………………………………………………………………………………..

































































































































