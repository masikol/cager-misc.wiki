## samtools_setop.py

### Descrition

The script performs set operations (intersection, union, difference) on read IDs that are mapped to different reference positions.

### Dependencies

- The script is written in Python, so you need Python interpreter (version 3.X) to use it. [Here you can download Python](https://www.python.org/downloads/).
- samtools. Tested on samtools 1.21.

## Usage:
```bash
python3 samtools_setop.py \
    [-f FLAG] [-F FLAG] \
    <BAM> <RNAME> \
    <POS_1> <SET_OPERATION> <POS_2>
```
### Options:
```
  BAM           -- BAM/SAM file of interest.
  RNAM          -- reference name, the same as RNAME column in BAM/SAM files.
  POS_1         -- a position within RNAME, left argument of the operation.
  POS_2         -- a position within RNAME, right argument of the operation.
  SET_OPERATION -- set operation to perform.
  -f            -- Consider only reads having all of the FLAGs present.
  -F            -- Consider only reads having none of the FLAGs present.
```

Allowed SET_OPERATION values:

- `I`: Intersection. Use it to list read IDs mapped to `POS_1` and `POS_2`.
- `D`: Difference. Use it to list read IDs mapped to `POS_1` but not to `POS_2`.
- `U`: Union. Use it to list read IDs mapped to `POS_1` or `POS_2`.

### Examples:

```bash
python3 samtools_setop.py \
    v1b_nan_F4.sorted.bam \
    Lpb_B-492_v1b \
    463585 I 469240
```

Specify SAM flags using `-f` and/or `-F` options (same things as in `samtools view`):

```bash
python3 samtools_setop.py \
    -f 16 -F 256 -F 2048 \
    my.bam \
    Lpb_B-492_v1b \
    463585 I 469240
```
