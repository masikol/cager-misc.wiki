## dna-summary

### Description

Script collects basic information (length, coverage, GC-content) from `.dna` [SPAdes](http://cab.spbu.ru/software/spades/) contigs in `contigs/`.

Script saves it's result in in file `dna-summary.txt` in tab-separated format.

Coverage can be extracted if file is named as SPAdes contig:

`NODE_1_length_61704_cov_114.517.dna`

### Dependencies

The script is written in Python, so you need Python interpreter (version 3.X) to use it. [Here you can download Python](https://www.python.org/downloads/).

### Options

```
-h (--help): print help message;

-v (--version): print version;

```

### Usage

Just run it in directory, where folder `contigs/` is located


```
python3 dna-summary.py
```