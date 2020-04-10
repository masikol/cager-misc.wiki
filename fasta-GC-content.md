## fasta_GC-content

### Description

Script calculates GC-content of each sequence in `*.fasta(.gz)` or `*.fa(.gz)` file(s).

In the end, script prints summary:

1. Total length of sequences processed.
2. Min, max and mean coverage (if SPAdes assembly file is processed).

### Explanation of output files

Each input file corresponds to single output file.

In ouput files, GC-content and length of each sequence is written, as well as summary in the end of file.

### Options

```
-h (--help): print help message;

-v (--version): print version;

-q (--quiet): do not print anything to console while working.

```

### Examples

Following command will process files `some_file.fasta` and `another_file.fa.gz`:

```
python3 fasta_GC-content.py some_file.fasta another_file.fa.gz
```

Following command will process all `*.fasta(.gz)` and `*.fa(.gz)` files in the working directory:

```
python3 fasta_GC-content.py
```