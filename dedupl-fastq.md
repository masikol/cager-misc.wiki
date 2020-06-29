## dedupl-fastq

### Description

This script is designed for deduplication of fastq files.

It looks through all fastq files in the working directory and writes deduplicated reads to directory `fastq_deduplicated` nested in the working directory. Eventually, all reads in result directory are unique.

The script considers sequences duplicated if their IDs are equal.

### Usage:

No arguments, just run it to process all fastq files in the working directory:

```
./dedupl-fastq.py
```