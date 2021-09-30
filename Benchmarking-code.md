# Inputs
The benchmarking tool takes as input:
* A "gold standard" output in [TAB delimited format](https://github.com/NCBI-Codeathons/psss-team2/wiki/Tab-delimited-representation-of-matches)
* The file paths to the query and reference contigs sets. The reference may comprise one or more paths to metagenomic samples.
* The path to an executable that will run the code being benchmarked. The benchmarked tool must accept two parameters: a path to the query metagenome and a path to one or more reference samples. 

These inputs are provided in [??Yaml file??]

# Outputs
The benchmarking tool runs the code to be benchmarked then produces a report that includes several metrics describing the "match" between the gold standard and the output of the tool.

[If time permits] Information about each run is stored in a database in order to allow comparisons across tools and/or data sets.

# Metrics measured
The following metrics are computed:

**true positive (TP)**:
  row in the output of the benchmarked tool that matches a roww in the gold
standard file

**true negative (TN)**:
  pair of contigs that is missing from the output of both the gold standard
and benchmarked tool

**false positive (FP)**:
  row in the output of the benchmarked tool that does not have a corresponding
row in the gold standard

**false negative (FN)**:
  row in the gold standard that does not have a corresponding row in the output
of the benchmarked tool

**precision**: 
  the number of TP divided by TP+FP

**recall**:
  the number of TP divided by TP+FN

**maximum memory usage**:
  [TODO] definitions for single thread, multi-thread, and distributed computation versions

**runtime**:
  [TODO] definitions for single thread, multi-thread, and distributed computation versions

Additional reports stratify the accuracy measures described above by the percent identity in the gold standard and by the length of the smaller contig in each pair within the gold standard.  When stratifying the data, only certain measures can be computed, specifically the true positives and false negatives if relying solely on information available in the truth,  hence, only recall can be plotted against the percent identity or length of contigs in the  gold standard.

If the tool being benchmarked produces information about the confidence in each containment reported we can also stratify the false positives by this confidence information, allowing us to plot the precision against either the length of contigs or reported confidence value.
