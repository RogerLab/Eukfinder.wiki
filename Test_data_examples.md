
# Example dataset to test Eukfinder with short read data
-  test data can be downloaded from [short_reads](https://perun.biochem.dal.ca/Eukfinder/test_files/short_reads_dataset/)

&nbsp;


## 1. Prepare short read using **Eukfinder read_prep**
&nbsp;

## Input files

paired fastq files
- <p>&nbsp;EUnkBact_overlap.al-con.ht2.R.1.fastq </p>
- <p>&nbsp;EUnkBact_overlap.al-con.ht2.R.2.fastq </p>
test host genome 
- <p>&nbsp;test.host.fasta </p>

&nbsp;
## Example command line to run Eukfinder read_prep with test data

     conda activate Eukfinder

     Eukfinder read_prep  --r1 EUnkBact_overlap.al-con.ht2.R.1.fastq --r2 EUnkBact_overlap.al-con.ht2.R.2.fastq  \
                          -n 10 --hcrop 10 -l 15 -t 15 --wsize 40 --qscore 25 --mlen 40  \
                          -i "adaptor_file_location" --hg test.host.fasta \
                          -o read_prep --cdb  "/path/to/Centrifuge_database" --mhlen 40

## Output files  

- <p>Two paired fastq files one unpaired fastq file</p>
    - read_prep_p.1.fastq</p>
    - read_prep_p.2.fastq</p>
 - one unpaired fastq file</p>
    - read_prep_p.1.fastq</p>

- <p>Two centrifuge result files for paired and unpaired reads</p>
    - read_prep_centrifuge_P</p>
    - read_prep_centrifuge_UP</p>

 read_prep output files can also be downloaded from [prep output](https://perun.biochem.dal.ca/Eukfinder/test_files/short_reads_workflow/shortread_preparation_results/)
 <p>&nbsp;&nbsp;

## 2. Short reads classification using **Eukfinder short_seqs**
&nbsp;

## Input files
- use the 5 output files from Eukfinder read_prep above
    
    - <p>Two paired fastq files one unpaired fastq file</p>
        - read_prep_p.1.fastq</p>
        - read_prep_p.2.fastq</p>
    - one unpaired fastq file</p>
        - read_prep_p.1.fastq</p>

    - <p>Two centrifuge result files for paired and unpaired reads</p>
        - read_prep_centrifuge_P</p>
        - read_prep_centrifuge_UP</p>

&nbsp;
## Example command to run Eukfinder short_seqs with test data

     conda activate Eukfinder

     Eukfinder short_seqs --r1 read_prep_p.1.fastq --r2 read_prep_p.2.fastq --un read_prep_p.1.fastq \
                          -o shortread_test -n 10 -z 10 -t T --max_m 100 \
                          -p "path/to/PLAST_DATABASE" -m "/path/to/PLAST_ID_MAP" \
                          -e 0.01 --pid 60 --cov 30  \
                          --cdb "/path/to/Centrifuge_database" --mhlen 50 \
                          --pclass read_prep_centrifuge_P --uclass read_prep_centrifuge_UP 


## Output files

- Located in Directory Eukfinder_results

- Up to six fastq files are possible (bacterial, archaeal, eukaryotic, viral, unknown and eukaryotic+unknown).  
&nbsp;Note this example includes only Archaea, Bacteria, Eukaryote and unknown sequences, so no Misc.fasta file will be created

    - shortread_test.Arch.fq (contigs classified as archaea)
    - shortread_test.Bact.fq (contigs classified as bacteria)
    - shortread_test.Euk.fq (contigs classified as eukaryote)
    - shortread_test.Unk.fq (unclassified contigs)
    - shortread_test.EUnk.fq  (combined eukaryote classified or unclassified contigs)
 
 Example output results can be downloaded from here: [short_seqs output](https://perun.biochem.dal.ca/Eukfinder/test_files/short_reads_workflow/shortread_preparation_results/TempEukfinder/)
<p>&nbsp;

&nbsp;
 

# Example dataset to test Eukfinder with long read data
-  test data can be downloaded from [longreads.fastq](https://perun.biochem.dal.ca/Eukfinder/test_files/long_reads_dataset/)

&nbsp;


## 1. Long reads classification
&nbsp;

## Input files

- longreads.fastq (this is example longread sequence data)

&nbsp;

## Example command to run Eukfinder_long with test data

     conda activate Eukfinder

     python eukfinder.py long_seqs -l longreads.fastq -o longreads_test  \
                                    -n 48 -z 6 -t False \
                                    -p "path/to/PLAST_DATABASE" -m "/path/to/PLAST_ID_MAP" \
                                    -e 0.01 --pid 60 --cov 30 \
                                    --cdb "/path/to/Centrifuge_database" --mhlen 100 

<p>
## Output files

- Located in Directory Eukfinder_results 

- Up to six fastq files possible (bacterial, archaeal, eukaryotic, viral, unknown and eukaryotic+unknown).  
&nbsp;Note this example includes only  Bacteria, Eukaryote and unknown sequences, so no Arch.fq or Misc.fq file will be created
    - longreads_test.Bact.fq (contigs classified as bacteria)
    - longreads_test.Euk.fq (contigs classified as eukaryote)
    - longreads_test.Unk.fq (unclassified contigs)
    - longreads_test.EUnk.fq  (contigs classified as eukaryote or unclassified )

Example output files can be downloaded from here: [long_seqs output](https://perun.biochem.dal.ca/Eukfinder/test_files/long_reads_workflow/longread_classification_results/TempEukfinder/)

