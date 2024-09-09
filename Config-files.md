# Config files
## groups.yaml
- Create taxonomic groups groups.yaml
  - ```Ingroup``` is for which is the target of the HGT
  - ```EGP``` is for which taxonomic groups to exclude from calculations
- In the following example we have proteins from the nematode _Meloidogyne incognita_ and we want to find HGTs from Non Metazoa species to our species. For that we set ```Ingroup``` to Metazoa and ```EGP``` to the suborder Tylenchida which our species belongs to, to allow for HGTs that may be present also in other Tylenchida species

```
---
Ingroup:
 33208: Metazoa
EGP:
 6300: Tylenchida
```
## config.yaml
- The config yaml file should be filled with the database full path. The file also contains parameters that can be changed.

```
---
max_threads: 4

# DB path
blast_db_path: nr    # blast: change to the local blast_db path
fasta_path: uniprot_sprot.fasta  # diamond: change to the local fasta path for sp, ur90, or custom database
mode: sp    # use blast for blast database, use sp for swissprot database, ur90 for uniref90 or custom database
data_type: AA    # data type DNA, AA

## Algorithm options
# prepare
ai_cutoff: 0
ahs_cutoff: 0
outg_pct_cutoff: 80
selection: "ai or ahs" # select sequences based on which metrics, another example "(ai or ahs) and outg_pct"
percent_identity: 100   # select hits equal or below this number
cutoffextend: 20    # when ingroup hit is found, we take this hit + n hits
number_hits_noingroup: 50   # when no ingroup hit is found, we take this number of hits
trimal: false
min_num_hits: 4   # select queries with at least that many blast hits
percentage_similar_hits: 0.7  # group queries based on this
# detect, clasify, evaluate
fastml: true  # Use fasttree instead of IQTree
node_support: 0  # nodes below that number will collapse
complex_per_ingroup: 20   # if D/(D+I) smaller than this then node is considered Ingroup
complex_per_donor: 80   # if D/(D+I) greater than this then node is considered Donor
complex_per_node: 90  # if node contains percent number of this category, it is assigned

# Program specific options
mafft_options: '--anysymbol --auto'
trimal_options: '-automated1'

#IQ-Tree
iqmodel: '-mset WAG,LG,JTT -AICc -mrate E,I,G,R'
ufbootstrap: 1000
iq_threads: 4
```
## classification.txt
- Classification file to further classify the taxonomic ranks. The file ```sample.classificiation_ingroup_Metazoa.txt``` is provided within depot directory which will be useful for most analyses of Non Metazoa to Metazoa HGTs
```
#rank members
NM_Eukaryota	Eukaryota;Viridiplantae;Fungi;Oomycota
Prokaryota	Bacteria;Archaea
Viriods	Viroids
Viruses	Viruses
```

**[!]** If the analysis does not use Metazoa as ingroup you have to change the classification file to include the Metazoa rank as shown below
```
#rank members
Eukaryota	Eukaryota;Viridiplantae;Fungi;Oomycota;Metazoa
Prokaryota	Bacteria;Archaea
Viriods	Viroids
Viruses	Viruses
```