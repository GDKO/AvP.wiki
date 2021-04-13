# Tutorial
## AvP prepare
Decide on the taxonomic group of interest (TOI) and the taxonomic groups to exclude (EGP). For example if we want to find non Metazoan origin of proteins in plant parasitic nematodes of the genus _Meloidogyne_ (suborder Tylenchina taxid=6300) we set TOI to 33208 (Metazoa) and EGP to 6300.
### Input files

1.  Similarity file
    - BLAST against NR
    ```
    blastp -query [proteins.fa] -db nr -outfmt 6 -seg no -evalue 1e-5 -out [blast.out]
    ```
    - Diamond against other database
    ```
    diamond blastp -q [proteins.fa] -d [db.fasta.dmnd] --evalue 1e-5 --max-target-seqs 500 --outfmt 6 qseqid sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore staxids --out [diamond.out]
    ```
2. Create ```groups.yaml``` file
    ```
    ---
    TOI:
     33208: Metazoa
    EGP:
     6300: Tylenchina
    ```
3.  AI features file
    - For NR use [Alienness](http://alienness.sophia.inra.fr/) webserver
    - For other databases use ```calculate_ai.py```. It will create a file called *_ai.out
    ```
    calculate_ai.py -i [diamond.out] -x groups.yaml
    ```