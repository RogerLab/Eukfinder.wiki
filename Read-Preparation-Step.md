## usage: 

        Eukfinder read_prep [-h] --r1 R1 --r2 R2 -n THREADS -i ILLUMINA_CLIP

                                 --hcrop HCROP -l LEADING_TRIM -t TRAIL_TRIM --wsize WSIZE

                                 --qscore QSCORE --mlen MLEN --mhlen MHLEN

                                 --hg HG -o OUT_NAME --cdb CDB


optional arguments:

  -h, --help            show this help message and exit

Required arguments:
  Description

  --r1 R1, --reads-r1 R1		left reads

  --r2 R2, --reads-r2 R2		right reads

  -n THREADS, --threads THREADS		 number of threads

  -i ILLUMINA_CLIP, --illumina-clip ILLUMINA_CLIP		adaptor file

  --hcrop HCROP, --head-crop HCROP		head trim

  -l LEADING_TRIM, --leading-trim LEADING_TRIM		leading trim
	
  -t TRAIL_TRIM, --trail-trim TRAIL_TRIM		trail trim

  --wsize WSIZE, --window-size WSIZE		sliding window size

  --qscore QSCORE, --quality-score QSCORE		quality score for trimming

  --mlen MLEN, --min-length MLEN		minimum length to be kept by trimmomatic

  --mhlen MHLEN, --min-hit-length MHLEN		minimum hit length by Centrifuge

  --hg HG, --host-genome HG		host genome to get map out

  -o OUT_NAME, --out_name OUT_NAME		out name

  --cdb CDB, --centrifuge-database CDB		path to centrifuge database


## shell example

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

