
## Installation
### Create environment with conda
- Conda
 - ```conda create --name avp python=3```
 - ```conda activate avp```
- Programs
  - ``` conda install -c bioconda mafft blast=2.9.0 trimal fasttree iqtree```
- Python libraries
  - ```pip install numpy networkx pyyaml ete3 six biopython docopt pybedtools```
- The first time you run any program it will create a database for nodes and names from the NCBI