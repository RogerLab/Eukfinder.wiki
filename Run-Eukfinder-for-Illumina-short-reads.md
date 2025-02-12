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
<p>&nbsp; -h, --help &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; shows the usage and list of parameters and exit</p>
<p>&nbsp; -p2, --ancillary-plast-database &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ANCILLARY_PLAST_DATABASE &nbsp; &nbsp; &nbsp; &nbsp; path to plast database</p>
<p>&nbsp; -m2, --ancillary-plast-id-map &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ANCILLARY_PLAST_ID_MAP &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; path to taxonomy map for plast database</p>
<p>&nbsp; --force-pdb, --force_plast_database &nbsp; &nbsp; &nbsp;  FORCE_PDB &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;use declared plast_database</p>
<p>&nbsp; -k  &nbsp; metaspade K-mer values, default values are: 21,33,55 but can be changed using this option </p><p>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;</p>

### Required arguments
<p>&nbsp; Description</p>
<p>&nbsp; --r1, --reads-r1 &nbsp; &nbsp; &nbsp; R1 &nbsp; left reads</p>
<p>&nbsp; --r2, --reads-r2 &nbsp; &nbsp; &nbsp; R2 &nbsp; right reads</p>
<p>&nbsp; --un, --un-pair-reads &nbsp; &nbsp; &nbsp; UN &nbsp; orphan reads</p>
<p>&nbsp;&nbsp; -o, --out_name &nbsp; &nbsp; &nbsp; OUT_NAME &nbsp; output directory for results</p>
<p>&nbsp;&nbsp; -n, --number-of-threads  &nbsp; &nbsp; &nbsp; NUMBER_OF_THREADS &nbsp; number of threads</p>
<p>&nbsp;&nbsp; -z, --number-of-chunks &nbsp; NUMBER_OF_CHUNKS &nbsp; number of chunks the input files is split into for processing with PLAST</p>
<p>&nbsp;&nbsp; -t, --taxonomy-update  &nbsp; &nbsp; &nbsp; TAXONOMY_UPDATE &nbsp; set to True the first time you run otherwise set to False</p>
<p>&nbsp;&nbsp; -p, --plast-database  &nbsp; &nbsp; &nbsp; PLAST_DATABASE &nbsp; path to downloaded (or created) PLAST database</p>
<p>&nbsp;&nbsp; -m, --plast-id-map  &nbsp; &nbsp; &nbsp; PLAST_ID_MAP &nbsp; path to downloaded (or created) PLAST database taxonomy map</p>
<p>&nbsp;&nbsp; -a, --acc2tax-database  &nbsp; &nbsp; &nbsp; ACC2TAX_DATABASE &nbsp; path to the downloaded acc2tax database</p>
<p>&nbsp; --cdb, --centrifuge-database  &nbsp; &nbsp; &nbsp; CDB &nbsp; path to downloaded (or created) Centrifuge database</p>
<p>&nbsp;&nbsp; -e, --e-value  &nbsp; &nbsp; &nbsp; E_VALUE &nbsp; e-value threshold for PLAST searches</p>
<p>&nbsp; --pid, --percent_id  &nbsp; &nbsp; &nbsp; PID &nbsp; percent identity to be used for PLAST searches</p>
<p>&nbsp; --cov, --coverage  &nbsp; &nbsp; &nbsp; COV &nbsp; percent coverage to be used for PLAST searches</p>
<p>&nbsp; --mhlen, --min-hit-length  &nbsp; &nbsp; &nbsp; MHLEN &nbsp; minimum hit length for Centrifuge searches </p>
<p>&nbsp; --pclass, --p-reads-class  &nbsp; &nbsp; &nbsp; PCLASS &nbsp; file name for classification results of paired reads</p>
<p>&nbsp; --uclass, --u-reads-class  &nbsp; &nbsp; &nbsp; UCLASS &nbsp; file name for for classification results of un-paired reads</p>
<p>&nbsp; --max_m, --max_memory  &nbsp; &nbsp; &nbsp; MAX_M &nbsp; maximum allocated memory for metaSpade assembly</p>

## Example command to run Eukfinder_short

     conda activate Eukfinder

     Eukfinder short_seqs --r1 "/path/to/R1.fastq" --r2 "/path/to/R2.fastq" --un "/path/to/UN.fastq" \
                          -o output_directory -n 10 -z 10 -t T --max_m 100 \
                          -p "path/to/PLAST_DATABASE" -m "/path/to/PLAST_ID_MAP" -e 0.01 --pid 60 --cov 30  \
                          -a "/path/to/acc2tax_database" \
                          --cdb "/path/to/Centrifuge_database" --mhlen 50 \
                          --pclass "/path/to/centrifuge_paired_results_file" --uclass "/path/to/centrifuge_unpaired_results_file" 
                          
