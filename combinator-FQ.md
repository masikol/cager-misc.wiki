## combinator-FQ

### Description

Script identifies adjacent contigs in order to facilitate further scaffolding.

It calculates LQ-coefficient, defined as follows:

![](LQ_definition.png)

Length of overlap is further referred to as *k*. *k-start* (*k-end*) denotes contig's prefix (suffix) of length *k*.

Ends of contigs are considered adjacent in following situations:

![](adjacent_contigs.png)

Format of input: multi-fasta file containing contigs.

Script supports contigs assembled by SPAdes and A5.

Script generates output table `combinator_output_FQ.tsv` of following format:

```
#  Contig name  Length  Coverage  GC(%)  Multiplicity  Annotation  Start         End
1  NODE_1...    304356  93.7155   34.12  1.2           [empty]     [S=E(NODE_22); ovl=127]  [E=rc_E(NODE_26); ovl=99]
...
```
In the section above:

- `[S=E(NODE_22); ovl=127]` means that k-start (`S`) of contig `NODE_1...` is identical to k-end (`E`) of contig `NODE_22`, where k is equal to 127 (`ovl=127`).

- `[E=rc_E(NODE_26); ovl=99]` means that k-end of contig `NODE_1...` is identical to reverse complement (`rc_`) k-end of contig `NODE_26`, where k is equal to 99 (`ovl=99`).


### Options

```
-h (--help): print help message;

-v (--version): print version;

-i (--mink): minimum k (in b.p.) to consider.
  Integer >0; Default if 21 b.p.

-a (--maxk): maximum k (in b.p.) to consider.
  Integer >0; Default is 127 b.p.

-k (--k-mer-len): exact k (in b.p.).
  If specified, '-i' and '-a' options are ignored.
  Integer >0; Disabled by default;

-p (--prefix): prefix of input output file.
  Disabled by default;
```

### Examples

```
  ./combinator-FQ.py contigs.fasta -k 127
```

```
  ./combinator-FQ.py another_contigs.fa -i 25 -a 300 -p another_contigs
```

If input file is omitted in command, combinator will search for (in alphabetical order) fasta file in working directory and ask for confirmation to process it:

```
  ./combinator-FQ.py -i 25 -a 300
```

If, e.g., file  `contigs.fasta` is in working directory, combinator will print this:

```
File 'contigs.fasta' is found and will be processed.
Press ENTER to process this file,
or enter 'h' to see help massage,
or enter 'q' to quit:>> 
```
