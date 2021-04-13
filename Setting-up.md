
# Installation
## Create environment with conda
- Conda
 - ```conda create --name avp python=3```
 - ```conda activate avp```
- Programs
  - ``` conda install -c bioconda mafft blast=2.9.0 trimal fasttree iqtree```
- Python libraries
  - ```pip install numpy networkx pyyaml ete3 six biopython docopt pybedtools```
- The first time you run any program it will create a database for nodes and names from the NCBI

# Databases
We recommend using BLAST with NR and Diamond with other databases.
## NR
A copy of NR should be present in the system. See here on [how to download NR](https://www.ncbi.nlm.nih.gov/books/NBK537770/).

## Other databases
### Swissprot
#### Make a diamond database from swissprot
- Install diamond from (https://github.com/bbuchfink/diamond/releases)
- Download swissport.gz database (ftp://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/complete/)
- Download taxdump.tar.gz from NCBI (ftp://ftp.ncbi.nlm.nih.gov/pub/taxonomy/)
  - ```mkdir taxdump```
  - ```tar xvf taxdump.tar.gz -C taxdump```
- Create taxid file with swissprot_to_acc2taxid.pl
  - ```swissprot_to_acc2taxid.py -i uniprot_sprot.fasta.gz -m swissprot > sp.taxids```
- Create Diamond db
  - ```diamond makedb --in uniprot_sprot.fasta.gz --taxonmap sp.taxids --db uniprot_sprot.fasta.dmnd --taxonnodes taxdump/nodes.dmp --taxonnames taxdump/names.dmp```


#### Using user-created databases
- swissprot
  - Run diamond
    - ```diamond blastp -d [database.dmnd] --max-target-seqs 500 -q [proteins.fasta] --evalue 1e-5 --outfmt 6 qseqid sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore staxids > [diamond.out]```