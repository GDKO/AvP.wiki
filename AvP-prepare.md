# Run AvP prepare
```
avp prepare -a [ai.out] -o [output_dir] -f [protein.fasta] -b [blast.out|diamond.out] -x groups.yaml -c config.yaml
```
- The following folders will be created inside output dir
  - ```tmp``` temporary files
  - ```fastagroups``` fasta sequences for each group
  - ```mafftgroups``` aligned fasta sequences for each group
- The following files will be created inside output dir
  - ```tmp/taxonomy_nexus.txt``` taxonomic lineage for each protein
  - ```groups.tsv``` file specifying the groups