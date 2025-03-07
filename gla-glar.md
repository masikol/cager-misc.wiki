## gla-glar: GLAde GLARer

### Description

The script finds long intergenic and inter-CDS regions in GenBank files.

### Dependencies

The script is written in Python, so you need Python interpreter (version 3.X) to use it. [Here you can download Python](https://www.python.org/downloads/).

### Input data

Input is a GenBank file. The script considers distances between `gene` and `CDS` features.

### Options

```
-h (--help): print help message;

-v (--version): print version and exit;

-g (--gap-length):
    Minimum length of an integenic region to report.
    Default value is 700 bp.

-m (--mean-frac):
    Intergenic regions longer than the specified value*mean will be reported, for each sequence.
    For example `-m 2` will report regions with length 2*mean.

-M (--median-frac):
    Intergenic regions longer than the specified value*median will be reported, for each sequence.
    For example `-M 2` will report regions with length 2*median.

```

### Examples

#### Example 1. `-g`: fixed length of intergenic regions

Report intergenic regions longer than 999 bp.

```bash
python3 gla-glar.py /mnt/data/Max/genomes/TMP21/annotation/prokka/v1/TMP21.gbk -g 1000
```

The script will then report coordinates of detected regions.

Sample output:

```
# INFO: gla-glar.py: GLAde GLARer version 1.0.a, 2025-03-07, by Maksim Sikolenko
LOCUS       Micrococcus_luteus_TMP21_v12515701 bp   DNA linear      26-FEB-2025
# INFO: Reporting intergenic regions longer than 999 bp.
611070-612932
819067-820185
1080029-1081160
1354217-1355615
1457046-1458334
```

#### Example 2. `-m`: report intergenic regions longer than five means

Report intergenic regions longer than 5 * *m*, where *m* is mean length of intergenic regions in a sequence.

```bash
python3 gla-glar.py /mnt/data/Max/genomes/TMP21/annotation/prokka/v1/TMP21.gbk -m 5
```

The script will calculate 5 * *m* for each sequence in the input file.

Sample output:
```
# INFO: gla-glar.py: GLAde GLARer version 1.0.a, 2025-03-07, by Maksim Sikolenko
LOCUS       Bacterium_gip_4_chr  3086171 bp    DNA     linear       05-FEB-2025
# INFO: Mean length of an intergenic region: 97 bp.
# INFO: Reporting intergenic regions longer than 484 bp.
68381-69407
88425-88554
97914-98892
LOCUS       pGIP_4-150            150098 bp    DNA     linear       05-FEB-2025
# INFO: Mean length of an intergenic region: 104 bp.
# INFO: Reporting intergenic regions longer than 519 bp.
5590-5854
33414-33747
71071-72061
```

#### Example 3. `-M`: report intergenic regions longer than five medians

Report intergenic regions longer than 5 * *M*, where *M* is median length of intergenic regions in a sequence.

```bash
python3 gla-glar.py /mnt/data/Max/genomes/TMP21/annotation/prokka/v1/TMP21.gbk -M 5
```

The script will calculate 5 * *M* for each sequence in the input file.

Sample output:
```
# INFO: gla-glar.py: GLAde GLARer version 1.0.a, 2025-03-07, by Maksim Sikolenko
LOCUS       Bacterium_gip_4_chr  3086171 bp    DNA     linear       05-FEB-2025
# INFO: Median length of an intergenic region: 52 bp.
# INFO: Reporting intergenic regions longer than 259 bp.
68381-69407
88425-88554
97914-98892
LOCUS       pGIP_4-150            150098 bp    DNA     linear       05-FEB-2025
# INFO: Median length of an intergenic region: 51 bp.
# INFO: Reporting intergenic regions longer than 254 bp.
5590-5854
33414-33747
71071-72061
```
