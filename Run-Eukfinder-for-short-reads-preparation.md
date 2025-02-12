## usage: 

        Eukfinder read_prep [-h] --r1 R1 --r2 R2 -n THREADS -i ILLUMINA_CLIP

                                 --hcrop HCROP -l LEADING_TRIM -t TRAIL_TRIM --wsize WSIZE

                                 --qscore QSCORE --mlen MLEN --mhlen MHLEN

                                 --hg HG -o OUT_NAME --cdb CDB


optional arguments:

  -h, --help            show this help message and exit


Required arguments:
  Description

  --r1, --reads-r1 &nbsp; &nbsp; &nbsp; R1 &nbsp; left reads

  --r2, --reads-r2 &nbsp; &nbsp; &nbsp; R2 &nbsp; right reads

  -n, --threads &nbsp; &nbsp; &nbsp; THREADS &nbsp; number of threads

  -i, --illumina-clip &nbsp; &nbsp; &nbsp; ILLUMINA_CLIP &nbsp; location of file containing adaptor sequences

  --hcrop, --head-crop &nbsp; &nbsp; &nbsp; HCROP &nbsp; specified number of bases to crop from the start of the read

  -l, --leading-trim &nbsp; &nbsp; &nbsp; LEADING_TRIM &nbsp; quality value threshold required for bases at the start of a read to be retained
	
  -t, --trail-trim &nbsp; &nbsp; &nbsp; TRAIL_TRIM &nbsp; quality value threshold required for bases at the end of a read to be retained

  --wsize, --window-size &nbsp; &nbsp; &nbsp; WSIZE &nbsp; number of bases to average across for accessing quality

  --qscore, --quality-score &nbsp; &nbsp; &nbsp; QSCORE &nbsp; quality score for trimming

  --mlen, --min-length &nbsp; &nbsp; &nbsp; MLEN &nbsp; minimum length read after trimming to be kept by trimmomatic

  --mhlen, --min-hit-length &nbsp; &nbsp; &nbsp; MHLEN &nbsp; minimum hit length by Centrifuge searches

  --hg, --host-genome &nbsp; &nbsp; &nbsp; HG &nbsp; path to host genome sequence, used for removal of host sequences

  -o, --out_name &nbsp; &nbsp; &nbsp; OUT_NAME &nbsp; output directory for results

  --cdb, --centrifuge-database &nbsp; &nbsp; &nbsp; CDB &nbsp; path to downloaded (or created) Centrifuge database


## Example command to run Eukfinder_prep

`#!/bin/bash`

`#$ -S /bin/bash`

`. /etc/profile`

`#$ -cwd`

`#$ -pe threaded 20`

`cd $PWD`

`# Read preparation`

`R1=Illumina_1.fastq`

`R2=Illumina_2.fastq`

`host=GCF_000001405.39_GRCh38.p13_genomic.fna`

`CentrifugeDB=Centrifuge_NewDB_Sept2020/`

`Adapter=TrueSeq2_NexteraSE-PE.fa`

`python3 eukfinder.py read_prep --r1 $R1 --r2 $R2 -n 20 --hcrop 10 -l 15 -t 15 --wsize 40 --qscore 25 --mlen 40 --hg $host -o Eukfinder_output --cdb $CentrifugeDB -i$Adapter  --mhlen 40`

