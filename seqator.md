## seqator

### Description

Script moves "[SPAdes](http://cab.spbu.ru/software/spades/)-like" `*.dna` files with coverage less than specified one from `./contigs/` directory to directory `./cov_below_x/`.

"SPAdes-like" means that name of file is of following format:
```
NODE_1_length_61704_cov_114.517.dna
```

If directory `./contigs/` contains no "SPAdes-like" files, seqator.py takes them from directory `./contigs/DNA Files`.

Moreover, seqator performs the same task on file `./contigs.fasta`, if it is located in the working directory. The script copies sequences having coverage below the threshold to a separate fasta file.

### Dependencies

The script is written in Python, so you need Python interpreter (version 3.X) to use it. [Here you can download Python](https://www.python.org/downloads/).

### Options

```
-h (--help): print help message;

-v (--version): print version;

```

### Usage

You can specify coverage threshold in command line:

```
python3 seqator.py 12
```

Or run just this, and script will ask you to enter threshold from keyboard:

```
python3 seqator.py
```