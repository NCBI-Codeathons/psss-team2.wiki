# Inputs
The benchmarking tool takes as input:
* A "gold standard" output in [TAB delimited format](https://github.com/NCBI-Codeathons/psss-team2/wiki/Tab-delimited-representation-of-matches)
* The file paths to the query and reference contigs sets. The reference may comprise one or more paths to metagenomic samples.
* The path to an executable that will run the code being benchmarked

These inputs are provided in [??Yaml file??]

## Outputs
The benchmarking tool runs the code to be benchmarked then produces a report that includes several metrics describing the "match" between the gold standard and the output of the tool.

[If time permits] Information about each run is stored in a database in order to allow comparisons across tools and/or data sets.