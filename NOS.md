## NOS

### Description

Script counts non-overalapping occurences of query sequence (and it's reverse complement "comrade") in `*.fasta(.gz)` and `*.fa(.gz)` file(s).

NOS means "non-overlapping subsequences".

The script saves it's output to file `NOS_output.txt`.

### Dependencies

The script is written in Python, so you need Python interpreter (version 3.X) to use it. [Here you can download Python](https://www.python.org/downloads/).

### Options:

```
-h (--help) --- print help message;
-v (--version) --- print version;
-q (--query) --- single-sequence fasta file containing query sequence;
```

Fasta files, in which script will search for query sequence, should be specified in command line without option.

### Examples:

```
python3 NOS.py -q query.fasta my_favourite_genome.fasta.gz another_genome.fa
```

Following command will process all `*.fasta(.gz)` and `*.fa(.gz)` files in the working directory and ask to input query sequence from keyboard:

```
python3 NOS.py
```