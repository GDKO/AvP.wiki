## Install the program and format the database ([instructions](https://github.com/GDKO/AvP/wiki/Setting-up))
For this tutorial we are going to use the swissprot database

## Prepare input files
1. Download the _C. elegans_ protein dataset and gff3 file from [WormBase](https://parasite.wormbase.org/Caenorhabditis_elegans_prjna13758)
2. Unzip both files

```
gunzip *.gz
```
3. Run diamond

```
diamond blastp -q caenorhabditis.*protein.fa -d ~/DB/uniprot_sprot.fasta.dmnd --evalue 1e-5 --max-target-seqs 500 --out cel_swissprot.out --outfmt 6 qseqid sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore staxids
```
4. Create ```groups.yaml``` file

```
---
Ingroup:
 33208: Metazoa
EGP:
 6231: Nematoda
```
5. Calculate Alien Index (AI) and other stats

```
~/software/AvP/aux_scripts/calculate_ai.py -i cel_swissprot.out -x groups.yaml
```
6. By default, AvP selects proteins based only on AI. For this tutorial we want to detect HGTs having AI or AHS above 0

```
awk '$4>0 || $7>0' cel_swissprot.out_ai.out >  cel_swissprot.out_AIg0_AHSg0.out
```