## mean_qual

### Description

Script calculates mean quality of reads in fastq file(s) (`*.fasta(.gz)` or `*.fa(.gz)`).


### Explanation of output file

`mean_qual` writes it's output to tab-separated file `./mean_qual_result.tsv`. In this file, nubmer of reads, mean quality and accuracy are written.

### Options

```
-h (--help): print help message;

-v (--version): print version;

-o (--outfile): output file. Default: './mean_qual_result.tsv'.

-p (--phred-offset): Phred offset (33 of 64). Default: 33.

```

### Usage

```
python3 mean_qual.py first.fastq second.fastq.gz third.fq.gz
```

Following command will process all `*.fastq(.gz)` and `*.fq(.gz)` files in the working directory:

```
python3 mean_qual.py
```