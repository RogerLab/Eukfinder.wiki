# Running Eukfinder with short read Illumina data requires two steps

 1. **Eukfinder read_prep** to remove adapters, low quality data, and host sequences
 2. **Eukfinder short_seqs** to classify short reads as bacterial, eukaryote, archaea, misc or unk, assemble those sequences indentified as Eukaryote or unknown using metaSdes, and then reclassify contigs



## 1. Preparing samples using Eukfinder read_prep

### Usage 

```text
        Eukfinder read_prep [-h] --r1 R1 --r2 R2 -n THREADS -i ILLUMINA_CLIP \
                                 --hcrop HCROP -l LEADING_TRIM -t TRAIL_TRIM --wsize WSIZE \
                                 --qscore QSCORE --mlen MLEN --mhlen MHLEN \
                                 --hg HG -o OUT_NAME  [--cdb Centrifuge_DB_common_filename_prefix]
```


  
### Required arguments:

  **Description**

  --r1, --reads-r1 &nbsp; R1
  - left fastq file,  must have .fastq or .fq ending it does not take gzipped files

  --r2, --reads-r2 &nbsp; R2
 - right fastq file,  must have .fastq or .fq endingit does not take gzipped files

  -n, --threads &nbsp;  THREADS 
  - number of threads
  
  -i, --illumina-clip &nbsp; ILLUMINA_CLIP &nbsp; 
  - location of file containing adaptor sequences

  --hcrop, --head-crop &nbsp; HCROP &nbsp; 
  - specified number of bases to crop from the start of the read

  -l, --leading-trim &nbsp;  LEADING_TRIM &nbsp; 
  - quality value threshold required for bases at the start of a read to be retained
	
  -t, --trail-trim &nbsp;  TRAIL_TRIM &nbsp; 
  - quality value threshold required for bases at the end of a read to be retained

  --wsize, --window-size &nbsp; WSIZE &nbsp; 
  - number of bases to average across for accessing quality

  --qscore, --quality-score &nbsp;  QSCORE &nbsp; 
  - quality score for trimming

  --mlen, --min-length &nbsp; MLEN &nbsp; 
  - minimum length of read after trimming to be kept by trimmomatic

 --mhlen, --min-hit-length  &nbsp; MHLEN &nbsp; 
- minimum hit length for Centrifuge searches it controls the minimum sequence length required for Centrifuge classification matches. Purpose is to filter out spurious short matches. A value of 50 works well for most datasets; lower values (e.g., 30-40) are more sensitive, catch shorter reads, but higher false-positive rate; higher values (e.g., 60-100) are more stringent, fewer false positives, but may miss real eukaryotic sequences</p>

 --hg, --host-genome &nbsp;  HG &nbsp; 
  - path to host genome sequence, used for removal of host sequences (NOTE you must specify a host genome)

 -o, --out_name &nbsp;  OUT_NAME &nbsp; 
  - prefix to be used for output files

  - **Important Note:**
The `-o` or `--out_name` parameter should be a simple filename prefix only.
It must not include any path (e.g., /home/user/output_prefix will cause an error).
Eukfinder saves all outputs to the current directory, and assumes it is writable.
Please make sure to run it inside a folder where you have permission to write files.


**optional arguments:**

  -h, --help  show this help message and exit

  --cdb, --centrifuge-database &nbsp; CDB &nbsp; 
  - path to downloaded (or created) **Basename** of Centrifuge index files
  - **Important Note:**
    Make sure to define the Centrifuge database using the common filename prefix 
(before .1.cf, .2.cf, etc.), not the full path to a single .cf file.

  --qenc, --quality-encoding (default value phred64)
  - allows you to change the fastq quality coding to PHRED+33 using value phred33


  

### Example command line to run Eukfinder read_prep

```text
     conda activate Eukfinder

     Eukfinder read_prep  --r1 "R1.fastq" --r2 "R2.fastq"  \
                          -n 10 --hcrop 10 -l 15 -t 15 --wsize 40 --qscore 25 --mlen 40  \
                          -i "adaptor_file" --hg "host_genome_file" \
                          -o "output_prefix"  --mhlen40 [--cdb Centrifuge_DB_common_filename_prefix]
```


  
### Expected output from Eukfinder read_prep

log file with run information from the script (Read_prep_date.log)
files needed as input for Eukfinder short_seqs
- paired and unpaired fastq files after removal of adapters, low quality and host reads 
   - output_prefix_p.1.fastq (--r1 input Eukfinder short_seqs)
   - output_prefix_p.2.fastq (--r2 input Eukfinder short_seqs)
   - output_prefix_un.fastq (--un input Eukfinder short_seqs)
- paired and unpaired centrifuge results 
   - output_prefix_centrifuge_P (--plcass input Eukfinder short_seqs)
   - output_prefix_centrifuge_UP (--ulcass input Eukfinder short_seqs)




### Note: 

We have created a special case of read_prep called **read_prep_env** that can be used when samples do not contain host reads that need to be removed like in environmental samples. This special case does not require you to specify a host genome. Other than --hg all other parameters are the same and can be used


### Example command line to run Eukfinder read_prep_env

```text
     conda activate Eukfinder

     Eukfinder read_prep_env  --r1 Raw_R1.fastq --r2 Raw_R2.fastq -n 10 --hcrop 10  \
                              -l 15 -t 15 --wsize 40 --qscore 25 --mlen 40  \
                              -i Adaptor.fa  -o OUTPUT_PREIFX  --mhlen 40 \
                              [--cdb Centrifuge_DB_common_filename_prefix]
```




## 2. Running Eukfinder short_seqs


### Usage

```text
     Eukfinder short_seqs [-h] --r1 R1 --r2 R2 --un UN -o OUT_NAME -n NUMBER_OF_THREADS \
                                 -z NUMBER_OF_CHUNKS -t TAXONOMY_UPDATE  \
                                 -e E_VALUE --pid PID --cov COV --max_m MAX_M  \
                                 --mhlen MHLEN --pclass PCLASS --uclass UCLASS  \
                                 [-p PLAST_DB -m PLAST_MAP --cdb Centrifuge_DB_common_filename_prefix]
```




  
### Required arguments

**Description**

&nbsp; --r1, --reads-r1 &nbsp; R1 &nbsp; </p>
- left fastq file from Eukfinder read_prep (output_prefix_p.1.fastq    from read_prep) </p>

&nbsp; --r2, --reads-r2 &nbsp; R2 &nbsp; 
- right fastq file from Eukfinder read_prep (output_prefix_p.2.fastq   from read_prep)</p>

&nbsp; --un, --un-pair-reads &nbsp; UN &nbsp; 
- unpaired fastq file from Eukfinder read_prep (output_prefix_un.fastq   from read_prep) </p>

&nbsp;&nbsp; -o, --out_name &nbsp; OUT_NAME &nbsp; 
- prefix for output results</p>
- **Important Note:**
The `-o` or `--out_name` parameter should be a simple filename prefix only.
It must not include any path (e.g., /home/user/output_prefix will cause an error).
Eukfinder saves all outputs to the current directory, and assumes it is writable.
Please make sure to run it inside a folder where you have permission to write files.

&nbsp;&nbsp; -n, --number-of-threads  &nbsp; NUMBER_OF_THREADS &nbsp; 
- number of threads, controls parallelization. Set based on available CPU cores. Higher values speed up processing but increase memory usage.</p>

&nbsp;&nbsp; -z, --number-of-chunks &nbsp; NUMBER_OF_CHUNKS &nbsp; 
- number of chunks the input files is split into for processing with PLAST. Higher values reduce memory per chunk put increase overhead. Recommendation is to use 2-4 for most datasets, for very large samples (>100M reads) try 4-8. </p>

&nbsp;&nbsp; -t, --taxonomy-update  &nbsp; TAXONOMY_UPDATE &nbsp; 
- set to True the first time you run otherwise set to False</p>

&nbsp;&nbsp; -e, --e-value  &nbsp; E_VALUE &nbsp; 
- e-value threshold for PLAST searches; lower values = more strigent</p>

&nbsp; --pid, --percent_id  &nbsp; PID &nbsp; 
- percent identity to be used for PLAST searches; higher values = more stringent</p>

&nbsp; --cov, --coverage  &nbsp; COV &nbsp; 
- percent coverage to be used for PLAST searches; higher value = more stringent</p>

&nbsp; --mhlen, --min-hit-length  &nbsp; MHLEN &nbsp; 
- minimum hit length for Centrifuge searches it controls the minimum sequence length required for Centrifuge classification matches. Purpose is to filter out spurious short matches. A value of 50 works well for most datasets; lower values (e.g., 30-40) are more sensitive, catch shorter reads, but higher false-positive rate; higher values (e.g., 60-100) are more stringent, fewer false positives, but may miss real eukaryotic sequences</p>

&nbsp; --pclass, --p-reads-class  &nbsp;  PCLASS &nbsp; 
- file name for classification results of paired reads from Eukfinder read_prep (output_prefix_centrifuge_P)<p>

&nbsp; --uclass, --u-reads-class  &nbsp; UCLASS &nbsp; 
- file name for for classification results of un-paired reads from Eukfinder read_prep (output_prefix_centrifuge_UP)</p>

&nbsp; --max_m, --max_memory  &nbsp; MAX_M &nbsp; 
- maximum allocated memory for metaSPAde assembly Controls RAM allocated to metaSPAdes assembly. Suggest 300 GB but typical range is 100-400 GB, set to ~80% of available RAM is a good gauge. </p>

&nbsp; 


  

**optional arguments:** 

&nbsp; -h, --help &nbsp;
- shows the usage and list of parameters and exit</p> 

&nbsp;&nbsp; -p, --plast-database  &nbsp; PLAST_DATABASE &nbsp; 
- path to downloaded (or created) PLAST database</p>

&nbsp;&nbsp; -m, --plast-id-map  &nbsp; PLAST_ID_MAP &nbsp; 
- path to downloaded (or created) PLAST database taxonomy map</p>

&nbsp; --cdb, --centrifuge-database  &nbsp; CDB &nbsp; 
- path to downloaded (or created) **Basename** of Centrifuge index files</p>
- **Important Note:**
    Make sure to define the Centrifuge database using the common filename prefix (before .1.cf, .2.cf, etc.), not the full path to a single .cf file.

&nbsp; -k  &nbsp; 
- metaSPAde K-mer values, default values are: 21,33,55 can be changed using this option </p><p>

  

### Example command to run Eukfinder short_seqs

```text
     conda activate Eukfinder

     Eukfinder short_seqs --r1 "paired_prep_R1.fastq" --r2 "paired_prep_R2.fastq" --un "unpaired_prep.fastq" \
                          -o output_prefix -n 20 -z 2 -t T --max_m 100 \
                          -e 0.01 --pid 80 --cov 30  --mhlen 50  \
                          --pclass "Centrifuge_paired_results_file" --uclass "Centrifuge_unpaired_results_file" 
```

- **Important Note:**

If you didn't download the whole databases using default setting, you need to add arguments for databases:

```text
     Eukfinder short_seqs --r1 "paired_prep_R1.fastq" --r2 "paired_prep_R2.fastq" --un "unpaired_prep.fastq" \
                          -o output_prefix -n 20 -z 2 -t T --max_m 100 \
                          -e 0.01 --pid 80 --cov 30  --mhlen 50  \
                          --pclass "Centrifuge_paired_results_file" --uclass "Centrifuge_unpaired_results_file" \
                          --cdb Centrifuge_DB_common_filename_prefix \
                          -p /path/to/PLAST_DB -m /path/to/PLAST_map
```
                     
### Expected output from Eukfinder short_seqs


 - log file (Class_DATE.log) - details of the script running 
 - **Eukfinder_results** folder - location of main results
 - **Eukfinder_Temps** folder - location of intermediate results

 &nbsp; 

**Eukfinder_results** folder:
- This will contain the classified assembled contigs (scf=scaffold) by classification type
- Naming format for files is: scf_output_prefix.Classification.fasta
-  There can be up to 6 different classification files: Euk, Unk, EUnk (combined Euk and Unk), Bact, Arch, and Misc. 


**Intermediate_data** folder:
contains folders of intermediate results 
   -  **tmps_output_prefix_DATE** - contains intermediate files from first round of classification
   -  **Classified_reads** -  contains classification results from the first round of classification 
   -  **output_prefix_metaspades_out** - contains metaSPAdes results 
   -  **Centrifuge_contig_classification** - contains classification results from second round Centrifuge classification of assembled contigs
   -  **tmps_scf_output_prefix_DATE**  contains intermediate files from second round of PLAST classification of assembled contigs



**Optimizing parameters for precision vs. recall**</p>
"Strict" mode (high precision, lower recall)</p>

&nbsp;   --mhlen 50 -e 0.01 --pid 60 --cov 30&nbsp;
&nbsp;  use Euk output only</p>

"Lenient" mode (balanced precision/recall)</p>
&nbsp;   --mhlen 30 -e 0.05 --pid 50 --cov 10&nbsp;
&nbsp;  use EUnk output</p>


