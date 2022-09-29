# Run AvP evaluate
```
avp evaluate -i [output_dir]/mafftgroups/ -t [output_dir]/fasttree_tree_results.txt -o [output_dir] -c config.yaml
```
- The following folders will be created inside output dir
  - ```alt_topology``` Contains all intermediate files for the phylogenetic analyses
- The following file will be created inside output dir
  - ```alt_topology_results.tsv``` results for the alternative topology analyses

## Output file
```alt_topology_results.tsv```
 - It is a tsv file with the following format (for the last column 1=True, 0=False)

  |gene|deltaL|p-AU|Significantly worse|
  |----------|-------------|------|---|