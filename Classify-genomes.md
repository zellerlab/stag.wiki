You need three inputs:
1. the genome fasta file(s) (`-i` or `-D`)
2. a STAG database for genomes (`-d`)
3. the path where to save the result (`-o`)

You can provide the input genome fasta with `-i`, if you want to classify only one genome (example `unknown_genome.fa`):
```
stag classify_genome -i unknown_genome.fa [...]
```
You can give as input all fasta files inside a directory with the `-D` command:
```
stag classify_genome -D directory/with/fasta/genomes [...]
```


Second, you need the STAG database (`-d`). You can either use one that we already compiled ([link](https://github.com/zellerlab/stag/wiki/Genomes-databases)), or you can create one yourself ([link](https://github.com/zellerlab/stag/wiki/Build-STAG-database-for-genomes)).

