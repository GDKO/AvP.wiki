# Run AvP detect
_**if fastml was set to false then substitute fasttree for iqtree**_

 ```
avp detect -i [output_dir]/mafftgroups/ -o [output_dir] -g [output_dir]/groups.tsv -t [output_dir]/tmp/taxonomy_nexus.txt -c config.yaml
```
- The following folders will be created inside output dir
  - ```fasttree``` phylogenetic results in newick format for each group
  - ```fasttree_nexus``` phylogenetic results in nexus format for each group. These are best for visualisation with the a tree viewer program like FigTree
- The following file will be created inside output dir
  - ```fasttree_general_results.txt``` shows general results for the analyses
  - ```fasttree_tree_results.txt``` shows the result for each protein