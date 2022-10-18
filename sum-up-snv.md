## sum-up-snv

### Description

Script for summarizing variation ant single specified position in SAM/BAM file.

It's output is simple and self-descriptive:
```
Position 3436:
Coverage: 53
A:    0 |   0,0%
T:    1 |   1,9%
G:    1 |   1,9%
C:   51 |  96,2%
*:    0 |   0,0%
```
, where `'*'` is a gap.

### Dependencies

- [samtools](https://github.com/samtools/samtools);
- the script is written in AWK, so you need AWK to use it;

The script is tested on mawk 1.3.4 20200120.

### Limitations

The script does **not** understand following [CIGAR operations](https://samtools.github.io/hts-specs/SAMv1.pdf): `=XPN`.

### Usage
```
   samtools view <bam/sam> | awk -f sum_up_snv.awk pos=<POS>
```
#### Example:
```
   samtools view my_mapping.bam | awk -f sum_up_snv.awk pos=1067
```