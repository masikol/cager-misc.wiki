## samtools_setop.py

### Descrition

The script performs set operations (intersection, unuin, difference) on read IDs that are mapped to different reference positions.

### Dependencies

- samtools

## Usage:
```bash
python3 samtools_setop.py \
    [-f FLAG] [-F FLAG] \
    <BAM> <RNAME> <POS_1> <SET_OPERATION> <POS_2>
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

- `I`': Intersection.
- `D`': Difference.
- `U`': Union.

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
