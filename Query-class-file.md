This file details how each end of a unique pair map, providing hit information and a raw count.

Example:

```tsv
## hit_l and hit_r: Y/N/M
## Where:
##   Y = Mapped to target
##   N = Not mapped to target
##   M = Mapped to multiple targets, but resolved via pairing
## hit_type: Same as extended stats, see GitHub README
#read_seqs	hit_l	hit_r	hit_type	count
AAAAAA|CCCCCC	Y	Y	match	99
```