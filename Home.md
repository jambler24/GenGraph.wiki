# Welcome to the GenGraph wiki!

Please follow the project to receive a notification on launch. 


## Requirements

[NetworkX 1.9.1](https://networkx.github.io/documentation/development/install.html) (Migration to NetworkX 2.0 to occur soon, as they are not compatible)

If [pip](https://pypi.python.org/pypi/pip) is installed, simply:
```
pip install networkx==1.9.1
```
A Whole genome alignment tool
[Mauve](http://darlinglab.org/mauve/mauve.html)
Specifically, progressiveMauve.

At least one of the following:
- [MAFFT](http://mafft.cbrc.jp/alignment/software/) (Recommended)
- [Clustal Omega](http://www.clustal.org/omega/)
- [Muscle](http://drive5.com/muscle/)

## Setup
1. Open GenGraph.py with a text editor / IDE of choice
2. If the aligners are not installed globally, insert the absolute paths to the installed alignment tools in their respective variables in the section starting at line 23.
3. Set the default local multiple sequence aligner on line 36.
4. Create the sequence input file. This is a tab delimited file with 4 columns:
```
seq_name        aln_name        seq_path        annotation_path
H37Rv           seq0        <path to fasta file>        <path to annotation gff/NA>
CDC1551         seq1        <path to fasta file>        <path to annotation gff/NA>
F11             seq2        <path to fasta file>        <path to annotation gff/NA>
```
- The column `seq_name` is any name used to identify an isolate.
- The column `aln_name` always contains seq(x) where x starts at 0 and increases.
- The column `seq_path` is the absolute path to the genome fasta file.
- The column `annotation_path` is _EITHER_ the absolute path to the annotation file in gff format _OR_ the string NA if no annotation file is available or needed.

## Basic usage
To create a genome graph:
```
python ./gengraph.py make_genome_graph --seq_file <sequence_input_file.txt> --out_file_name <file name>
```

## Tools

### Extract original sequence
Creates a fasta file for the isolate requested from the genome graph. 
```
python ./gengraph.py extract_fasta_file --graph_file <graph.xml> --isolate <isolate required> --out_file_name <file name for fasta>
```
### Extract region
Extract a region of a sequence for an isolate (For example to return the sequence of a gene).
```
python ./gengraph.py extract_region --graph_file <graph.xml> --isolate <isolate required> --extract_sequence_range <start position> <stop position>
```
### Extract pan-transcriptome
Generates a pan-transriptome in fasta format using the annotations provided in the sequence file. A .csv file is also created containing genes identified to be homologous. 
```
python ./gengraph.py extract_pan_transcriptome --graph_file <graph.xml> --seq_file <sequence_input_file.txt> --out_file_name <prefix for output files>
```

### Ancestral genome extraction
Generates a hypothetical ancestral genome and adds the path to the genome graph. The ancestral genome can then be extracted as a fasta file.
```
python ./gengraph.py extract_ancesteral_genome --out_file_name <prefix for output files> --graph_file <graph.xml>
```

## Under development
- Generating a consensus sequence from raw reads
- Read mapping to the genome graph