# Welcome to the microcluster comm-avoiding-cuts-cc wiki!

We have created additional scripts in this repository to make it easier for educators with small clusters to perform experiments using this impressive code, originally reported in:



## How to test out this software

# Explanation of the Contents in microcluster_testing

The contents of this directory contain the necessary inputs and scripts to run our experiments and an results directory with our results.  

### input-graphs

Contains a number of subdirectories of graphs divided by experiment.  

The names of the directories indicate what types of graphs they contain. A few examples: mc means the graphs are intended to be ran with the minimum cut algorithm, pcc means they are intended to be ran with the parallel connected components algorithm, er stands for Erdos-Renyi, ws stands for Watts-Strogatz, and so on. 

Not all of these graphs have a script to run experiments on them. Simple_graphs and rr_network_test_graphs were largely used for intermediate testing and fully fledged experiments were not done on them.

Note that the need_reformat graph is a directory used for graphs derived from data that still need to be cleaned/reformatted before use with this code.

### test/results

Contains subdirectories that correspond to the experiments we ran.  Within each of the subdirectories is a number of .txt files. Each one of the .txt files contains the output for all of the trials and different numbers of processes run on that graph.

For mincut (square_root) experiments the order of the output is:
Path to graph file, seed, number of processes, vertices, edges, total execution time, MPI or communication time, the number of trials per process, concurrency, value of the mincut

For parallel connected components (parallel_cc) experiments the order of the output is:
Path to graph file, seed, number of processes, vertices, edges, total execution time, MPI or communication time, “cc”, number of connected components

### mac_test_runner_scripts

Contains scripts for running our experiments.  Each of our experiments is designed to run on multiple graphs and also varying number of processes.  For each graph and number of processes combination we run 5 trials.

Note: if you run any of the scripts exactly as we did you will write over our results.  If you don’t want to do that you can simply specify a different output directory.

Also note: there are certain scripts that were used by us simply to run multiple experiments over one night/weekend; these may or may not have an output directory parameter. If the various experiments included are too unrelated, the output directory parameter was often omitted at this level, since the experiments were not to be all lumped into one directory.

-------------------------------------------------------------------------------------------------------------

#### Running an Experiment on a Single Graph:

The following two scripts are the base of all of our other experiment runners but also are useful on their own. They both take a single graph and run either the mincut or parallel connected components algorithm on that graph with varying numbers of processes, 5 trials each. Note that they both also require a host file (a list of your cluster’s nodes) and the maximum number of processes your system can run at once. If your system can run more than 40 processes, which was our maximum capacity, altering these two scripts to contain process numbers more suitable for your system would be strongly recommended. These scripts, as they are, will run 3, 4, 5, 6, 8, 10, 12, 16, 20, 24, 32, 40 processes, or up until the maximum processes input as the last parameter.

##### mc_test_mac.sh
A helper script for all of our minimum cut experiment runners.  This scripts takes one graph and tries a varying number of processes, each with 5 trials.

General Usage:
```
./mc_test_mac.sh GRAPH.in HOST_FILE MAX_PROCS > OUTPUT.txt 
```

##### pcc_test_mac.sh
A helper script for all parallel connected components experiment runners. 
General Usage:
```
./pcc_test_mac.sh GRAPH.in MAX_PROCS > OUTPUT.txt 
```
-------------------------------------------------------------------------------------------------------------

#### Running Larger Experiments:

The following scripts pass in related graphs to the mc_test_mac.sh or pcc_test_mac.sh scripts above and put the outputs in the same directory for analysis.

-------------------------------------------------------------------------------------------------------------

##### Mc_dense_rmat_runner.sh
This script is designed for running the minimum cut algorithm on multiple size of dense RMAT graphs with equal and high density.  

General Usage:
```
./mc_dense_rmat_runner_mac.sh INPUT_DIR OUTPUT_DIR MAX_PROCS
```

To run it exactly as we did:
```
./mc_dense_rmat_runner_mac.sh ../input_graphs/mc_rmat_inputs ../test_results/mc_rmat_results/ 40
```
This will output 10 .txt files into test_results/mc_rmat_results, one for each of the different sized graphs.  

##### mc_er_runner_mac.sh

Script for running tests on multiple sizes of Erdos-Renyi graphs, all degree 32.

General Usage:
```
./mc_er_runner_mac.sh INPUT_DIR OUTPUT_DIR MAX_PROCS
```
To run it exactly as we did:
```
./mc_er_runner_mac.sh ../input_graphs/mc_er_inputs ../test_results/mc_er_results/ 40
```

#### mc_sparse_er_runner_no_rr_mac.sh

Scripts for runnings tests on multiple sizes of Erdos-Renyi graphs with varying degrees, but the same density.  This is also designed to be run without round robin scheduling.

General Usage:
```
./mc_sparse_er_runner_no_rr_mac.sh  INPUT_DIR OUTPUT_DIR HOST_FILE MAX_PROCS
```
To run it exactly as we did:
```
./mc_sparse_er_runner_no_rr_mac.sh ../input_graphs/mc_er_inputs/ ../test_results/mc_sparse_er_no_rr_results/ 40
```


##### mc_sparse_er_runner_rr_mac.sh

This is the same as mc_sparse_er_runner_no_rr_mac.sh except that is designed with round robin scheduling.

General Usage:
```
./mc_sparse_er_runner_rr_mac.sh INPUT_DIR OUTPUT_DIR HOST_FILE MAX_PROCS
```
To run it exactly as we did:
```
./mc_sparse_er_runner_rr_mac.sh ../input_graphs/mc_er_inputs/ ../test_results/mc_sparse_er_reults/
```


##### mc_sparse_ws_runner_mac.sh

Similar to the mc_sparse_er_runners this script runs on multiple sizes of graphs with matching density. However this script runs on Watts-Strogatz graphs instead.  

General Usage:
```
./mc_sparse_ws_runner_mac.sh INPUT_DIR OUTPUT_DIR HOST_FILE MAX_PROCS
```
To run it exactly as we did:
```
./mc_sparse_ws_runner_mac.sh ../input_graphs/mc_ws_inputs/ ../test_results/mc_sparse_ws_results/
```

##### pcc_fig_3_replicate.sh

This script is our attempt at replicating figure 3 from the communication avoiding minimum cuts paper which demonstrates strong scaling for the parallel connected components algorithm.  It runs tests on an RMAT graphs with 128,000 vertices and 256 Million edges. 

General Usage:
```
./pcc_fig_3_replicate.sh OUTPUT_DIR HOST_FILE MAX_PROCS
```
To run it exactly as we did:
```
./pcc_fig_3_replicate.sh ../test_results/pcc_fig_3_results/ /media.cluster_files/cluster_nodes_rr 40
```



