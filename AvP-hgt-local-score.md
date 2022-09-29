Run hgt local score

```
hgt_local_score.py -f [gff_file|bed_file] -a [ai.out] -t [output_dir]/fasttree_tree_results.txt -m [0|1] 
```

- Gff file (```-m 0```) has to be in the following format

|scaffold | source | mRNA | start | end | score | strand | frame | ID=transcript;Parent=gene |
|--|--|--|--|--|--|--|--|--|

- Bed file (```-m 1```) has to be in the following format

|scaffold | start | end | transcript |
|--|--|--|--|