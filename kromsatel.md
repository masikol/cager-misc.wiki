## kromsatel

### Description

Script cleans misamplified SARS-Cov-2 reads.

### Dependencies

1. **Python 3** (https://www.python.org/). The script is tested on Python interpreter version 3.8.5.

  The script is written in Python 3X and won't work on Python 2X.

2. **BLAST+** toolkit.

   It can be downloaded here: ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/

   **Installation:**

   - Linux: download tarball, unpack it and add `bin/` directory from unpacked tree to `PATH` variable.
     (this should also work for macOS)

   - Windows: download `.exe` executable, run it and follow installation. Do not forget to add "BLAST+" to `PATH` during installation (you will see corresponding checkbox at one of installation steps). It is a trap with BLAST+ 2.10.0 on Windows, we recommend to use BLAST+ 2.9.0 (see [Using on Windows](https://www.github.com/masikol/barapost/wiki/Using-on-Windows)) for details.

   "kromsatel" has been tested on Linux with BLAST+ version 2.10.1+.

3. Following Python packages:

   - `numpy` (tested on version 1.19.2)
   - `pandas` (tested on version 1.1.3)

   They can be installed with following command: `pip3 install numpy pandas`

### Creating database

To create database of SARS-Cov-2 fragments, do the following:

```
cd fragments-db
makeblastdb -in nCoV-2019_ref-fragments.fasta -dbtype nucl -parse_seqids
```

### Usage

```
./kromsatel.py <YOUR_READS> -d fragments-db/nCoV-2019_ref-fragments.fasta
```

You can also pass number of threads with `-t` option to align your reads in parallel. Further "cleaning" is still not paralleled :(.


### Example
```
./kromsatel.py corona_reads.fastq -d fragments-db/nCoV-2019_ref-fragments.fasta
```

### Output file

For the example above, output file will have name `cleaned_corona_reads.fastq` and will be located is the same directory as `corona_reads.fastq`.