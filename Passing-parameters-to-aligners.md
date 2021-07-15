# Passing parameters to aligners

In GenGraph, alignment happens in 2 stages. First, the identification of co-linear blocks to identify large structural events (block aligner), then realignment within those blocks to determine the nucleotide level alignment (multiple sequence alignment or MSA). 

Different alignment tools perform better at certain tasks, and for some organisms particular parameters are needed. Alignment of a thousand viral genomes is very different to aligning ten closely related _M. tuberculosis_ genomes. 

To keep the command short and facilitate reproducibility, a parameter file for the block aligner and MSA can be provided. 


## Flags
For the block alignment:

`--block_aligner_params ./params_block_align.txt `

For the MSA:

`--node_msa_params ./params_local_align.txt `

Where the file name is arbitrary but requires the .txt extension. 

## Structure of parameter files

The parameter.txt files have the following flag equals value or just flag format:

```
# Comment
## Also a comment
--retree = 1
-t = 6
--use-gpu
```

To find these parameters, please consult the manual of your alignment tool of preference. 

If you would like to see a MSA or block alignment tool supported, please open an issue with the name of the tool and a link to the homepage. 

