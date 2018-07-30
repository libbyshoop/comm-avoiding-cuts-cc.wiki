## Explanation of the contents in input generators

The scripts used and/or written by us were
Node_num_variation.sh
Rmat_driver.sh
Small_density_variation.sh
Sparse_ws_generator.sh

#### node_num_variation.sh

This code was adjusted for our 10 node cluster.  This is a file for generating many regular graphs with the same degree but varying numbers of vertices.

Usage:
```
./node_num_variation.sh DEGREE OUTPUT_DIR
```
This will output the graph files in the specified output directory.

#### rmat_driver.sh

This generates an rmat graph using PaRMAT.  

Usage:
```
./rmat_driver.sh VERTICES EDGES THREADS > OUTPUT_DIR/GRAPH_FILE
```
Note: along with the graph file this will output a file called out.txt every time.  

#### Small_density_variation.sh

This script is also adjusted for our 10 node cluster.  This script generates many different regular graphs with the same number of vertices, but with varying degree.  

Usage:
```
./small_density_variation.sh VERTICES OUTPUT_DIR
```

#### sparse_ws_generator.sh

This script creates a number of sparse Watts-Strogratz graphs of varying sizes but the same overall density designed for our experiments.    

Usage:
```
./sparse_ws_generator.sh OUTPUT_DIR
```
