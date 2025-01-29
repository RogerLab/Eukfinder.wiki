## usage
     Eukfinder long_seqs [-h] -l LONG_SEQS -o OUT_NAME --mhlen MHLEN --cdb
                                CDB -n NUMBER_OF_THREADS -z NUMBER_OF_CHUNKS -t
                                TAXONOMY_UPDATE -p PLAST_DATABASE -m PLAST_ID_MAP
                                -a ACC2TAX_DATABASE -e E_VALUE --pid PID --cov COV

### optional arguments:
  -h, --help            show this help message and exit

### Required arguments:
<p>&nbsp; Description</p>
<p>&nbsp; -l LONG_SEQS, --long-seqs LONG_SEQS&nbsp; &nbsp; &nbsp;long sequences file</p>
<p>&nbsp; -o OUT_NAME, --out_name OUT_NAME&nbsp; &nbsp; &nbsp;out name</p>
<p>&nbsp; --mhlen MHLEN, --min-hit-length MHLEN&nbsp; &nbsp; &nbsp;minimum hit length</p>
<p>&nbsp; --cdb CDB, --centrifuge-database CDB&nbsp; &nbsp; &nbsp;path to centrifuge database</p>
<p>&nbsp; -n NUMBER_OF_THREADS, --number-of-threads NUMBER_OF_THREADS&nbsp; &nbsp; &nbsp;Number of threads</p>
<p>&nbsp; -z NUMBER_OF_CHUNKS, --number-of-chunks NUMBER_OF_CHUNKS&nbsp; &nbsp; Number of chunks to split a file&nbsp;</p>
<p>&nbsp; -t TAXONOMY_UPDATE, --taxonomy-update TAXONOMY_UPDATE&nbsp; &nbsp; &nbsp;Set to True the first time the program is used. Otherwise set to False</p><p>&nbsp; -p PLAST_DATABASE, --plast-database PLAST_DATABASE&nbsp; &nbsp; &nbsp;path to plast database</p>
<p>&nbsp; -m PLAST_ID_MAP, --plast-id-map PLAST_ID_MAP&nbsp; &nbsp; &nbsp;path to taxonomy map for plast database</p>
<p>&nbsp; -a ACC2TAX_DATABASE, --acc2tax-database ACC2TAX_DATABASE&nbsp; &nbsp; path to acc2tax database&nbsp;</p>
<p>&nbsp; -e E_VALUE, --e-value E_VALUE&nbsp; &nbsp; &nbsp;threshold for plast searches</p>
<p>&nbsp; --pid PID, --percent_id PID&nbsp; &nbsp; &nbsp;percentage identity for plast searches</p>
<p>&nbsp; --cov COV, --coverage COV&nbsp; &nbsp; &nbsp;percentage coverage for plast searches</p>

## shell example
`#!/bin/bash`

`#$ -S /bin/bash`

`. /etc/profile`

`#$ -cwd`

`#$ -pe threaded 20`

`cd $PWD`

`input=your-contings.fasta`

`prefix=your_outname`

`# path to databases`

`plastdb=PlastDB_Jun2020.fasta.nal`

`plastmap=PlastDB_Jun2020_map.txt`

`centrifuge=Centrifuge_NewDB_Sept2020`

`acc2tax=Acc2Tax_Feb122021/`

`python eukfinder.py long_seqs -l $input -n 48 -z 6 --mhlen 100 -t False \`

`&nbsp; &nbsp; &nbsp; -p $plastdb -m $plastmap -a $acc2tax -e 0.01 --pid 60 --cov 30 -o $prefix --cdb $centrifuge`

`# Use 'eukfinder.py long_seqs -h ' for help message`

`# Set '-t T' if it is the first time the program is used`
