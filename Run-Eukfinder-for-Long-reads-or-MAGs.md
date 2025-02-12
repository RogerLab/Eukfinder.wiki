## usage
     Eukfinder long_seqs [-h] -l LONG_SEQS -o OUT_NAME --mhlen MHLEN --cdb
                                CDB -n NUMBER_OF_THREADS -z NUMBER_OF_CHUNKS -t
                                TAXONOMY_UPDATE -p PLAST_DATABASE -m PLAST_ID_MAP
                                -a ACC2TAX_DATABASE -e E_VALUE --pid PID --cov COV

### optional arguments:
  -h, --help            show this help message and exit

### Required arguments:
<p>&nbsp; Description</p>
<p>&nbsp;&nbsp; -l, --long-seqs &nbsp; &nbsp; &nbsp; LONG_SEQS &nbsp; file containing input sequences (assembled contigs or long read sequencing data)</p>
<p>&nbsp;&nbsp; -o, --out_name &nbsp; &nbsp; &nbsp; OUT_NAME &nbsp; output directory for results</p>
<p>&nbsp; --mhlen, --min-hit-length &nbsp; &nbsp; &nbsp; MHLEN &nbsp; minimum hit length for Centrifuge searches </p>
<p>&nbsp; --cdb, --centrifuge-database &nbsp; &nbsp; &nbsp; CDB &nbsp; path to downloaded (or created) Centrifuge database</p>
<p>&nbsp;&nbsp; -n, --number-of-threads &nbsp; &nbsp; &nbsp; NUMBER_OF_THREADS &nbsp; number of threads</p>
<p>&nbsp;&nbsp; -z, --number-of-chunks &nbsp; &nbsp; &nbsp; NUMBER_OF_CHUNKS &nbsp; number of chunks each input files is split into for processing with PLAST</p>
<p>&nbsp;&nbsp; -t, --taxonomy-update &nbsp; &nbsp; &nbsp; TAXONOMY_UPDATE &nbsp;set to True the first time you run otherwise set to False</p><p>&nbsp;&nbsp; -p, --plast-database PLAST_DATABASE &nbsp; path to downloaded (or created) PLAST database</p>
<p>&nbsp;&nbsp; -m, --plast-id-map &nbsp; &nbsp; &nbsp; PLAST_ID_MAP &nbsp; path to downloaded (or created) PLAST database taxonomy map</p>
<p>&nbsp;&nbsp; -a, --acc2tax-database &nbsp; &nbsp; &nbsp; ACC2TAX_DATABASE &nbsp; path to the downloaded acc2tax database </p>
<p>&nbsp;&nbsp; -e, --e-value &nbsp; &nbsp; &nbsp; E_VALUE &nbsp; e-value threshold for PLAST searches</p>
<p>&nbsp; --pid, --percent_id &nbsp; &nbsp; &nbsp; PID &nbsp; percent identity to be used for PLAST searches</p>
<p>&nbsp; --cov, --coverage &nbsp; &nbsp; &nbsp; COV &nbsp; percent coverage to be used for PLAST searches</p>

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
