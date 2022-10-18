## fastq2fasta

### Description

Script converts (`*.fastq(.gz)` or `*.fq(.gz)`) files to fasta format.

### Dependencies

The script is written in Python, so you need Python interpreter (version 3.X) to use it. [Here you can download Python](https://www.python.org/downloads/).

### Options

```
-h (--help): print help message;

-v (--version): print version;

```

### Usage

```
python3 fastq2fasta.py first.fastq second.fastq.gz third.fq.gz
```

Following command will process all `*.fastq(.gz)` and `*.fq(.gz)` files in the working directory:

```
python3 fastq2fasta.py
```