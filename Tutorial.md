## Install the program and format the database ([instructions](https://github.com/GDKO/AvP/wiki/Setting-up))
For this tutorial we are going to use the swissprot database

## Prepare input files
1. Download the _C. elegans_ protein dataset and gff3 file from [WormBase](https://parasite.wormbase.org/Caenorhabditis_elegans_prjna13758)
2. Unzip both files

    ```gunzip *.gz```
3. Run diamond

    ```diamond blastp -q caenorhabditis.*protein.fa -d ~/DB/uniprot_sprot.fasta.dmnd --evalue 1e-5 --max-target-seqs 500 --out cel_swissprot.out --outfmt 6 qseqid sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore staxids```