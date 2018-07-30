## Explanation of the contents in utils/

#### __init__.py

Empty script

#### clean_node_nums.py

 A script for cleaning up any graph text files that have node numbers within the edgelist that are higher than the total number of nodes. Although our generators do not create this issue, certain datasets can, especially after reformatting. 
Note that this script assumes the file is in the standard format with the header line and num nodes num edges line before an edge list. If it is not, use one of the other scripts in this directory or one of your own scripts to clean it up.

Usage:
```
python3 ./clean_node_nums.py INPUT_FILE > OUTPUT_DIR/OUTPUT_FILE
```

#### convert_to_dimacs.py

A script for converting our current format (header comment and a line with number of nodes and number of edges followed by the edge lest with weights) into the DIMACS format.

Usage: 
```
python ./convert_to_dimacs INPUT_FILE HEADER_COMMENT > OUTPUT_DIR/OUTPUT_FILE 
```

#### count_nodes_edges.py

A simple script for checking the number of nodes and edges in a graph.  This was used for debugging purposes of our cleanup scripts. 
Usage:
```
./count_nodes_edges.py INPUT_GRAPH
```

#### cut.py

A script that computes the minimum cut of the graph. It outputs the weight of the minimum cut followed by an array of nodes on one side of the partition and then the array of nodes of the other side of the partition.

Usage:
```
./cut.py < GRAPH_FILE
```

#### generate.py

A script for generating graphs using networkx generators.

Usage:
```
./generate.py ‘networkx_graph_gen(parameters)’ VERTICES OTHER_OPTIONS > OUTPUT_DIR/GRAPH_FILE
```
For example to create a very small connected Watts-Strogatz graph:
```
./generate.py ‘connected_watts_strogatz_graph(4, 2, 0,2) 4 -s 1234
```
For documentation on the other types of networkx graphs that this generator can make along with their parameters follow this link: https://networkx.github.io/documentation/stable/reference/generators.html

#### io_utils.py

Some helpful functions used by other files for graph generation

#### largest_cc.py

A script for finding the largest connected components in a graph. Useful when a dataset is disconnected because the minimum cut algorithm only works on connected graphs.  This way we can run the minimum cut algorithm on the largest connected component of the dataset.

Usage:
```
python ./largest_cc.py INPUT_FILE > OUTPUT_DIR/OUTPUT_FILE
```

#### snap_cleanup.py

A script for cleaning up unweighted SNAP graphs encoded by pairs of nodes on each line, each representing individual edges.

Usage:
```
Python ./snap_cleanup.py INPUT_FILE > OUTPUT_DIR/OUTPUT_FILE
```

