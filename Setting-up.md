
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
- Install diamond from (https://github.com/bbuchfink/diamond/releases)
- Download [taxdump](ftp://ftp.ncbi.nlm.nih.gov/pub/taxonomy/) from NCBI 
  - ```mkdir taxdump```
  - ```tar xvf taxdump.tar.gz -C taxdump```
### Swissprot
- Download [SwissProt](ftp://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/complete/)
- Create taxid file with acc2taxid.py
  - ```acc2taxid.py -i uniprot_sprot.fasta.gz -m swissprot > sp.taxids```
- Create Diamond db
  - ```diamond makedb --in uniprot_sprot.fasta.gz --taxonmap sp.taxids --db uniprot_sprot.fasta.dmnd --taxonnodes taxdump/nodes.dmp --taxonnames taxdump/names.dmp```
### Uniref90
- Download [Uniref90](https://www.uniprot.org/downloads)
- Rename headers with sed
  - ```sed 's/>/Uniref90|/' <(zcat uniref90.fasta.gz) | gzip > uniref90.fasta.fixed.gz```
- Create taxid file with acc2taxid.py
  - ```acc2taxid.py -i uniref90.fasta.fixed.gz -m uniref > un.taxids```
- Create Diamond db
  - ```diamond makedb --in uniref90.fasta.fixed.gz --taxonmap un.taxids --db uniref90.fasta.dmnd --taxonnodes taxdump/nodes.dmp --taxonnames taxdump/names.dmp```
### Custom databases
- Fasta headers should be in the following format 
  - ```>DB|Accession TaxID=Number (ex. >Uniref90|Q6GZX3 TaxID=654924)```
- Create taxid file with acc2taxid.py
  - ```acc2taxid.py -i [custom DB] -m uniref > db.taxids```
- Create Diamond db
  - ```diamond makedb --in [custom DB]  --taxonmap db.taxids --db db.fasta.dmnd --taxonnodes taxdump/nodes.dmp --taxonnames taxdump/names.dmp```