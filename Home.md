#Welcome to the GenGraph wiki!

Please follow the project to receive a notification on launch. 


##Requirements

[NetworkX](https://networkx.github.io/documentation/development/install.html)

If pip is installed, simply:
```
pip install networkx
```
A Whole genome alignment tool
[Mauve](http://darlinglab.org/mauve/mauve.html)
Specifically, progressiveMauve.

At least one of the following:
[MAFFT](http://mafft.cbrc.jp/alignment/software/)
[Clustal Omega](http://www.clustal.org/omega/)
[Muscle](http://drive5.com/muscle/)

##Setup
1. Open GenGraph.py with a text editor / IDE of choice
2. IF the aligners are not installed globally, insert the absolute paths to the installed alignment tools in their respective variables in the section starting at line 23.
3. Set the default local multiple sequence aligner on line 36.
4. Create the sequence input file. This is a tab delimited file with 4 columns:
```
seq_name        aln_name        seq_path        annotation_path
H37Rv           seq0        <path to fasta file>        <path to annotation gff/NA>
CDC1551           seq1        <path to fasta file>        <path to annotation gff/NA>
```

##Basic usage



##Tools

###Extract pan-transcriptome