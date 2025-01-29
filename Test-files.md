 Test files can be downloaded from [test files](https://perun.biochem.dal.ca/Eukfinder/test_files/)

# Examples

## 1. Preparation steps for short reads: run Trimmomatics, Bowtie2, Centrifuge
### Input files
paired fastq files and host genome [short_reads](https://perun.biochem.dal.ca/Eukfinder/test_files/short_reads_dataset/)
<p>&nbsp;EUnkBact_overlap.al-con.ht2.R.1.fastq </p>
<p>&nbsp;EUnkBact_overlap.al-con.ht2.R.2.fastq </p>
<p>&nbsp;test.host.fasta </p>


### Output files
[prep output](https://perun.biochem.dal.ca/Eukfinder/test_files/short_reads_workflow/shortread_preparation_results/)
- <p>Two paired fastq files and one unpaired fastq file</p>
<p>&nbsp;&nbsp;read_prep_p.1.fastq</p>
<p>&nbsp;&nbsp;read_prep_p.2.fastq</p>
<p>&nbsp;&nbsp;read_prep_p.1.fastq</p>

- <p>Two centrifuge result files for paired and unpaired reads</p>
<p>&nbsp;&nbsp;read_prep_centrifuge_P</p>
<p>&nbsp;&nbsp;read_prep_centrifuge_UP</p>

## 2. Short reads classification
###  Input files: cleaned reads and centrifuge results from prep step: [input for short-seqs](https://perun.biochem.dal.ca/Eukfinder/test_files/short_reads_workflow/shortread_preparation_results/)

<p>&nbsp;&nbsp;2 paired fastq files</p>
<p>&nbsp;&nbsp;1 unpaired fastq file</p>
<p>&nbsp;&nbsp;centrifuge results for paired and unpaired reads</p>


### Output files:

Directory Name: TempEukfinder/Classified_contigs 
[short_seqs output](https://perun.biochem.dal.ca/Eukfinder/test_files/short_reads_workflow/shortread_preparation_results/TempEukfinder/)


Up to five fasta files containing bacterial, archeal, eukaryotic, viral, and eukaryotic+unknown contigs:

- Arch.fasta (contigs classified as archaea)
- Bact.fasta (contigs classified as bacteria)
- Euk.fasta (contigs classified as eukaryote)
- Misc.fasta (contigs classified as virus)
- EUnk.fasta  (contigs classified as eukaryote or unclassified )



## 3. Long reads classification
###   Input files: 
You can input either long read, a fastq file, or assembled contigs, a fasta file. Here we use a long read fastq file as example.

long read fastq file [long reads](https://perun.biochem.dal.ca/Eukfinder/test_files/long_reads_dataset/)
   longreads.fastq <br>
   
###   [Output files](https://perun.biochem.dal.ca/Eukfinder/test_files/long_reads_workflow/longread_classification_results/TempEukfinder/)

Directory Name: [TempEukfinder](https://perun.biochem.dal.ca/Eukfinder/test_files/long_reads_workflow/longread_classification_results/TempEukfinder/)


Up to five fasta files containing bacterial, archeal, eukaryotic, viral, and eukaryotic+unknown contigs:

- Arch.fasta (contigs classified as archaea)
- Bact.fasta (contigs classified as bacteria)
- Euk.fasta (contigs classified as eukaryote)
- Misc.fasta (contigs classified as virus)
- EUnk.fasta  (contigs classified as eukaryote or unclassified )

