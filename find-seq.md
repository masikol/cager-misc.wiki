## find-seq

### Description

Script finds fasta record(s) in `*.fasta(.gz)` or `*.fa(.gz)` file by given sequence header
  and prints found record(s) to stdout.

### Options

```
-h (--help): print help message;

-v (--version): print version;
```

### Usage

To find all fasta records in file `some_seqs.fasta` whose headers contain string `length_114`, you should run:

```
python3 find-seq.py length_114 some_seqs.fasta
```