You need two inputs to classify gene sequences:
- a fasta file with the genes to annotate;
- a stag database constructed for the genes that you want to annotate.

Given a fasta file (let's say `unknown_seq.fasta`) that contains the genes to annotate;, like this:
```
>geneA
ATCTTACGTTAGCTACGATCGATCGATTATTGCAGTTTCGATCGATCGATCGATCGGGCTATACACGATCA
>geneB
GGATCGTTAGCTACGATCGATCGATTATTGCAGTTTCGATCGATCGATCGATCGGGCTATACACGAGCATTCGT
>geneC
AAGCTTAGCTACGATCGATCGATTATTGCAGTTTCGATCGATCGATCGATCGGGCTATACACGATCAA
```

And a stag database `test_db.stagDB` which was trained on the gene family of interest, you can annotate the sequences in `unknown_seq.fasta` with:
```
stag classify -d test_db.stagDB -i unknown_seq.fasta
```

The output is:
```
sequence	taxonomy
geneA	d__Bacteria;p__Firmicutes;c__Bacilli;o__Staphylococcales;f__Staphylococcaceae;g__Staphylococcus
geneB	d__Bacteria
geneC	d__Bacteria;p__Proteobacteria;c__Gammaproteobacteria
```

