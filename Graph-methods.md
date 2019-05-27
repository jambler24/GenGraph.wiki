# These are some of the methods available for GenGraph genome graph objects

All methods available to NetworkX MultiDiGraph are also available.  


## To retrieve a sequence string from the graph
```
gg_object.get_sequence(region_start, region_stop, seq_name)
```

Example use: 
Where mtb_gg_object is a GenGraph object containing multiple genomes including H37Rv, and the carB gene sequence is found in MTB isolate H37Rv at position 1557101 - 1560448.
```
>>> carB_sequence = mtb_gg_object(1557101, 1560448, 'H37Rv')
>>> print(carB_sequence)
GTGCCCCGTCGCACCG...GGGGCGTCGAGCGGTGA
```