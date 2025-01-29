## usage
     Eukfinder short_seqs [-h] --r1 R1 --r2 R2 --un UN -o OUT_NAME -n
                                 NUMBER_OF_THREADS -z NUMBER_OF_CHUNKS -t
                                 TAXONOMY_UPDATE -p PLAST_DATABASE -m PLAST_ID_MAP
                                 [-p2 ANCILLARY_PLAST_DATABASE]
                                 [-m2 ANCILLARY_PLAST_ID_MAP]
                                 [--force-pdb FORCE_PDB] -a ACC2TAX_DATABASE --cdb
                                 CDB -e E_VALUE --pid PID --cov COV --max_m MAX_M
                                 --mhlen MHLEN --pclass PCLASS --uclass UCLASS


### optional arguments
<p>&nbsp; -h, --help&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; show this help message and exit</p>
<p>&nbsp; -p2 ANCILLARY_PLAST_DATABASE, --ancillary-plast-database ANCILLARY_PLAST_DATABASE&nbsp; &nbsp; &nbsp; &nbsp;path to plast database</p>
<p>&nbsp; -m2 ANCILLARY_PLAST_ID_MAP, --ancillary-plast-id-map ANCILLARY_PLAST_ID_MAP&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp;path to taxonomy map for plast database</p>
<p>&nbsp; --force-pdb FORCE_PDB, --force_plast_database FORCE_PDB&nbsp; &nbsp; &nbsp; &nbsp;&nbsp; &nbsp; &nbsp; &nbsp;&nbsp;impose the declared plast_database</p><p></p><p>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;</p>

### Required arguments
<p>&nbsp; Description</p><p>&nbsp; --r1 R1, --reads-r1 R1&nbsp; &nbsp; &nbsp; &nbsp;left reads</p><p>&nbsp; --r2 R2, --reads-r2 R2&nbsp; &nbsp; &nbsp; &nbsp;right reads</p><p>&nbsp; --un UN, --un-pair-reads UN&nbsp; &nbsp; &nbsp; &nbsp;orphan reads</p><p>&nbsp; -o OUT_NAME, --out_name OUT_NAME&nbsp; &nbsp; &nbsp; &nbsp;out name</p><p>&nbsp; -n NUMBER_OF_THREADS, --number-of-threads NUMBER_OF_THREADS&nbsp; &nbsp; &nbsp; &nbsp;Number of threads</p><p>&nbsp; -z NUMBER_OF_CHUNKS, --number-of-chunks NUMBER_OF_CHUNKS&nbsp; &nbsp; &nbsp; &nbsp;Number of chunks to split a file</p><p>&nbsp; -t TAXONOMY_UPDATE, --taxonomy-update TAXONOMY_UPDATE&nbsp; &nbsp; &nbsp; &nbsp;Set to True the first time the program is used.&nbsp;Otherwise set to False</p><p>&nbsp; -p PLAST_DATABASE, --plast-database PLAST_DATABASE&nbsp; &nbsp; &nbsp; &nbsp;path to plast database</p><p>&nbsp; -m PLAST_ID_MAP, --plast-id-map PLAST_ID_MAP&nbsp; &nbsp; &nbsp; &nbsp;path to taxonomy map for plast database</p><p>&nbsp; -a ACC2TAX_DATABASE, --acc2tax-database ACC2TAX_DATABASE&nbsp; &nbsp; &nbsp; &nbsp;path to acc2tax database</p><p>&nbsp; --cdb CDB, --centrifuge-database CDB&nbsp; &nbsp; &nbsp; &nbsp;path to centrifuge database</p><p>&nbsp; -e E_VALUE, --e-value E_VALUE&nbsp; &nbsp; &nbsp; &nbsp;threshold for plast searches</p><p>&nbsp; --pid PID, --percent_id PID&nbsp; &nbsp; &nbsp; &nbsp;percentage identity for plast searches</p><p>&nbsp; --cov COV, --coverage COV&nbsp; &nbsp; &nbsp; &nbsp;percentage coverage for plast searches</p><p>&nbsp; --max_m MAX_M, --max_memory MAX_M&nbsp; &nbsp; &nbsp; &nbsp;Maximum memomry allocated to carry out an assembly</p><p>&nbsp; --mhlen MHLEN, --min-hit-length MHLEN&nbsp; &nbsp; &nbsp; &nbsp;Maximum memomry allocated to carry out an assembly</p><p>&nbsp; --pclass PCLASS, --p-reads-class PCLASS&nbsp; &nbsp; &nbsp; &nbsp;Classification for pair end reads</p><p>&nbsp; --uclass UCLASS, --u-reads-class UCLASS&nbsp; &nbsp; &nbsp; &nbsp;Classification for un-pair end reads</p><p></p>

### shell example
`#!/bin/bash`

`#$ -S /bin/bash`

`. /etc/profile`

`#$ -cwd`

`#$ -pe threaded 20`

`cd $PWD`

`R1=test_p.1.fastq`

`R2=test_p.2.fastq`
`unR=test_un.fastq`

`ctfgP=test_centrifuge_P`

`ctfgUP=test_centrifuge_UP`

`out=test_euk`

`PlastDB=PlastDB_full_Jun2020/PlastDB_Jun2020.fasta.nal`

`PlastMap=PlastDB_Jun2020_map.txt`

`ctfgDB=Centrifuge_NewDB_Sept2020`

`Acc2TaxDB=Acc2Tax_Feb122021/`

`eukfinder.py short_seqs --r1 $R1 --r2 $R2 --un $unR --pclass $ctfgP --uclass $ctfgUP -o $out -n 24 -z 6 -t False --max_mem 100 -p $PlastDB -m $PlastMap -a $Acc2TaxDB -e 0.01 --pid 80 --cov 30 --cdb $ctfgDB&nbsp; --mhlen 40`


`### Use 'eukfinder.py short_seqs -h ' for help message`

`### Set '-t T' if it is the first time the program is used`