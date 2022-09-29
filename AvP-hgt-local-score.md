Run hgt local score

```
hgt_local_score.py -f [gff_file|bed_file] -a [ai.out] -t [output_dir]/fasttree_tree_results.txt -m [0|1] 
```

- Gff file (```-m 0```) has to be in the following format

    |scaffold | source | mRNA | start | end | score | strand | frame | ID=transcript;Parent=gene |
    |--|--|--|--|--|--|--|--|--|

- Bed file (```-m 1```) has to be in the following format for only the mRNAs

    |scaffold | start | end | transcript |
    |--|--|--|--|

- The following file will be created inside output dir ```*prox.txt```

## Output file
- ```*prox.txt``` is a tsv file with no header with the following format

|result|alignment_file|tree_file|protein_name| HGT string | score |
|----------|-------------|------|---|--- |---|

The score is between -1 and 1, with -1 meaning a possible contamination or an HGT-rich region and 1 an HGT event

- The HGT string is comprised of the neighboring genes (k_value)

| Letter| Description | 
|------|-------------|
| X  | gene of interest |
| N  | Not an HGT, AI>0 or AvP=N |
| H  | HGT, AvP=H| 
| C  | Complex, AvP=C | 
| L  | Low probability for HGT, 0<AI<30 and no tree processed in AvP        |
| P  | Probable HGT, AI>30 and no tree processed in AvP  |
| -  | Unknown, no blast hits    |