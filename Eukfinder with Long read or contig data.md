# Running Eukfinder with long read data (PACBIO or ONT) or assembled contigs
**Notes**
 - long read data is assumed to have already gone through basecalling, adapter trimming and quality control before using Eukfinder and should be in fastq format (.fastq or .fq)
 - assembled contigs are expected to be in fasta format (.fasta or .fa)

&nbsp; 
## Usage
     Eukfinder long_seqs [-h] -l LONG_SEQS -o OUT_NAME --mhlen MHLEN --cdb CBD
                                -n NUMBER_OF_THREADS -z NUMBER_OF_CHUNKS 
                                -t TAXONOMY_UPDATE -p PLAST_DATABASE -m PLAST_ID_MAP
                                -e E_VALUE --pid PID --cov COV

&nbsp; 

  
## Required arguments:

  **Description**

&nbsp;&nbsp; -l, --long-seqs &nbsp; LONG_SEQS
 - file containing input sequences (assembled contigs or long read sequencing data)</p>

&nbsp;&nbsp; -o, --out_name &nbsp; OUT_NAME &nbsp; 
- prefix for output results

&nbsp; --mhlen, --min-hit-length &nbsp; MHLEN &nbsp; 
 - minimum hit length for Centrifuge searches 

&nbsp;--cdb, --centrifuge-database &nbsp; CDB &nbsp;  
 - path to downloaded (or created) Centrifuge database

&nbsp; -n, --number-of-threads &nbsp; NUMBER_OF_THREADS &nbsp; 
 - number of threads
 
&nbsp;&nbsp; -z, --number-of-chunks &nbsp; NUMBER_OF_CHUNKS &nbsp; 
- number of chunks the input files is split into for processing with PLAST</p>

&nbsp;&nbsp; -t, --taxonomy-update  &nbsp; TAXONOMY_UPDATE &nbsp; 
- set to True the first time you run otherwise set to False</p>

&nbsp;&nbsp; -p, --plast-database  &nbsp; PLAST_DATABASE &nbsp; 
- path to downloaded (or created) PLAST database</p>

&nbsp;&nbsp; -m, --plast-id-map  &nbsp; PLAST_ID_MAP &nbsp; 
- path to downloaded (or created) PLAST database taxonomy map</p>

&nbsp;&nbsp; -e, --e-value  &nbsp; E_VALUE &nbsp; 
- e-value threshold for PLAST searches</p>

&nbsp; --pid, --percent_id  &nbsp; PID &nbsp; 
- percent identity to be used for PLAST searches</p>

&nbsp; --cov, --coverage  &nbsp; COV &nbsp; 
- percent coverage to be used for PLAST searches</p>

&nbsp; 
## optional arguments:
  -h, --help 
   - show this help message and exit

</p>
&nbsp; 

  &nbsp; 

## Example command to run Eukfinder_long

     conda activate Eukfinder

     python eukfinder.py long_seqs -l "long_read.fq or contig.fa file" -o output_prefix  \
                                    -n 48 -z 6 -t False \
                                    -p "path/to/PLAST_DATABASE" -m "/path/to/PLAST_ID_MAP" \
                                    -e 0.01 --pid 60 --cov 30 \
                                    --cdb "/path/to/Centrifuge_database" --mhlen 100 

<p>
 &nbsp; 

  &nbsp; 


                     
## Expected output from Eukfinder long_seqs


 - log file (Long_seqs_DATE.log) - details of the script running 
 - **Eukfinder_results** folder - location of main results
 - **tmps_output_prefix_date** folder - location of intermediate results

 &nbsp; 

**Eukfinder_results** folder:
- this will contain the classified long read or contig data by classification type 
  -  There can be up to 6 different classification files: Euk, Unk, EUnk (combined Euk and Unk), Bact, Arch, and Misc 
- final result format will vary depending on input sequence type 
  - long read fastq files will result in fastq files with naming format of: output_prefix.Classification_type.un.fq
  - assembled read files will result in fasta files with naming format of: output_prefix.Classification_type.fasta
<p>
 &nbsp; 

**tmps_output_prefix_date** folder:
- contains intermediate results 
   -  classification results from Centrifuge 
   -  intermediate files from PLAST classification 



