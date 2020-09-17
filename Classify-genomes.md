WARNING: CLASSIFICATION OF GENOMES NEED TO BE UPDATED
--

It is possible to classify genomes and MAGs with the command `stag classify_genome`.

You will need a genome stag database and a genome in fasta format:
```
stag classify_genome -d genome_DB.stagDB -i genome_seq.fasta
```

It is possible to classify all genomes in a directory with the parameter `-D`.

**Warning:** The command `stag classify genome` as well as this page are still under development/construction.