## Usage
     Eukfinder short_seqs [-h] --r1 R1 --r2 R2 --un UN -o OUT_NAME -n
                                 NUMBER_OF_THREADS -z NUMBER_OF_CHUNKS -t
                                 TAXONOMY_UPDATE -p PLAST_DATABASE -m PLAST_ID_MAP
                                 [-p2 ANCILLARY_PLAST_DATABASE]
                                 [-m2 ANCILLARY_PLAST_ID_MAP]
                                 [--force-pdb FORCE_PDB] -a ACC2TAX_DATABASE --cdb
                                 CDB -e E_VALUE --pid PID --cov COV --max_m MAX_M
                                 --mhlen MHLEN --pclass PCLASS --uclass UCLASS


### optional arguments
<p>&nbsp; -h, --help&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; shows the usage and list of parameters and exit</p>
<p>&nbsp; -p2, --ancillary-plast-database &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ANCILLARY_PLAST_DATABASE &nbsp; &nbsp; &nbsp; &nbsp; path to plast database</p>
<p>&nbsp; -m2, --ancillary-plast-id-map &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ANCILLARY_PLAST_ID_MAP &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; path to taxonomy map for plast database</p>
<p>&nbsp; --force-pdb, --force_plast_database &nbsp; &nbsp; &nbsp;  FORCE_PDB &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;use declared plast_database</p><p></p><p>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;</p>

### Required arguments
<p>&nbsp; Description</p>
<p>&nbsp; --r1, --reads-r1 &nbsp; &nbsp; &nbsp; R1 &nbsp; &nbsp; &nbsp; left reads</p>
<p>&nbsp; --r2, --reads-r2 &nbsp; &nbsp; &nbsp; R2 &nbsp; &nbsp; &nbsp; right reads</p>
<p>&nbsp; --un, --un-pair-reads &nbsp; &nbsp; &nbsp; UN &nbsp; &nbsp; &nbsp; orphan reads</p>
<p>&nbsp; -o, --out_name &nbsp; &nbsp; &nbsp; OUT_NAME &nbsp; &nbsp; &nbsp; output directory for results</p>
<p>&nbsp; -n, --number-of-threads  &nbsp; &nbsp; &nbsp; NUMBER_OF_THREADS &nbsp; &nbsp; &nbsp; Number of threads</p>
<p>&nbsp; -z, --number-of-chunks  &nbsp; &nbsp; &nbsp; NUMBER_OF_CHUNKS &nbsp; &nbsp; &nbsp; Number of chunks to split a file</p>
<p>&nbsp; -t, --taxonomy-update  &nbsp; &nbsp; &nbsp; TAXONOMY_UPDATE &nbsp; &nbsp; &nbsp; Set to True the first time the program is run. &nbsp; Otherwise set to False.</p>
<p>&nbsp; -p PLAST_DATABASE, --plast-database PLAST_DATABASE&nbsp; &nbsp; &nbsp; &nbsp;path to plast database</p>
<p>&nbsp; -m PLAST_ID_MAP, --plast-id-map PLAST_ID_MAP&nbsp; &nbsp; &nbsp; &nbsp;path to taxonomy map for plast database</p>
<p>&nbsp; -a ACC2TAX_DATABASE, --acc2tax-database ACC2TAX_DATABASE&nbsp; &nbsp; &nbsp; &nbsp;path to acc2tax database</p>
<p>&nbsp; --cdb CDB, --centrifuge-database CDB&nbsp; &nbsp; &nbsp; &nbsp;path to centrifuge database</p>
<p>&nbsp; -e E_VALUE, --e-value E_VALUE&nbsp; &nbsp; &nbsp; &nbsp;threshold for plast searches</p>
<p>&nbsp; --pid PID, --percent_id PID&nbsp; &nbsp; &nbsp; &nbsp;percentage identity for plast searches</p>
<p>&nbsp; --cov COV, --coverage COV&nbsp; &nbsp; &nbsp; &nbsp;percentage coverage for plast searches</p>
<p>&nbsp; --max_m MAX_M, --max_memory MAX_M&nbsp; &nbsp; &nbsp; &nbsp;Maximum memomry allocated to carry out an assembly</p>
<p>&nbsp; --mhlen MHLEN, --min-hit-length MHLEN&nbsp; &nbsp; &nbsp; &nbsp;Maximum memomry allocated to carry out an assembly</p>
<p>&nbsp; --pclass PCLASS, --p-reads-class PCLASS&nbsp; &nbsp; &nbsp; &nbsp;Classification for pair end reads</p>
<p>&nbsp; --uclass UCLASS, --u-reads-class UCLASS&nbsp; &nbsp; &nbsp; &nbsp;Classification for un-pair end reads</p>

## Example

R1="/path/to/your/R.1.fastq"

R2="/path/to/your/R.2.fastq"

host_genome="/path/to/your/host_genome.fasta"

centrifuge="/path/to/your/Centrifuge_DB/Centrifuge_DB"  # base name without .1.cf, etc.

adapters="/path/to/adapter_file"

conda activate eukfinder

eukfinder read_prep \
&nbsp;&nbsp;&nbsp;&nbsp; --r1 "$R1" \
&nbsp;&nbsp;&nbsp;&nbsp;     --r2 "$R2" \
&nbsp;&nbsp;&nbsp;&nbsp;     -n 20 \
&nbsp;&nbsp;&nbsp;&nbsp;     --hcrop 5 \
&nbsp;&nbsp;&nbsp;&nbsp;     -l 10 \
&nbsp;&nbsp;&nbsp;&nbsp;     -t 7 \
&nbsp;&nbsp;&nbsp;&nbsp;     --wsize 40 \
&nbsp;&nbsp;&nbsp;&nbsp;     --qscore 25 \
&nbsp;&nbsp;&nbsp;&nbsp;     --mlen 30 \
&nbsp;&nbsp;&nbsp;&nbsp;     --mhlen 30 \
&nbsp;&nbsp;&nbsp;&nbsp;     --hg "$host_genome" \
&nbsp;&nbsp;&nbsp;&nbsp;     -o "$output_dir" \
&nbsp;&nbsp;&nbsp;&nbsp;     --cdb "$centrifuge" \
&nbsp;&nbsp;&nbsp;&nbsp;     -i "$adapters"

conda deactivate