# Identifying contig similarity across metagenomic datasets

This project contains code for evaluating the performance and accuracy of tools for identifying the similarity between one or more query contigs and a "reference" collection of metagenomic samples.

In the initial implementation, the focus is solely on containment relationships.

## Problem Definition
For the purposes of this application, we define a "match" between two contigs as one of the following cases:

### Containment
Given contigs A of length lenA and B of length lenB, we say that A and B have a containment
relationship if an alignment exists between A and B that has higher than 95% identity within the aligned
region, and that covers more than 95% of the length of the shortest contig. 

A containment should be reported irrespective of whether the query is the longer or the shorter
among the contigs in the containment.  

Assume the length of contig A is 1000 bp and the length of contig B is 4000, the following
are examples of valid containment relationships.

#### A completely contained
```
| qseqid | sseqid | pident | length | mismatch | gapopen | qstart | qend | sstart | send | evalue | bitscore |
|--------|--------|--------|--------|----------|---------|--------|------|--------|------|--------|----------|
|    A   |    B   |  98.2  |  1000  |     *    |     *   |   1    | 1000 |  2000  | 3000 |    *   |     *    |
```
#### A has "overhang" at 5' end
```
| qseqid | sseqid | pident | length | mismatch | gapopen | qstart | qend | sstart | send | evalue | bitscore |
|--------|--------|--------|--------|----------|---------|--------|------|--------|------|--------|----------|
|    A   |    B   |  97.0  |  960   |     *    |     *   |   40   | 1000 |   1    |  960 |    *   |     *    |
```
#### A has overhangs at both ends
```
| qseqid | sseqid | pident | length | mismatch | gapopen | qstart | qend | sstart | send | evalue | bitscore |
|--------|--------|--------|--------|----------|---------|--------|------|--------|------|--------|----------|
|    A   |    B   |  96.7  |  965   |     *    |     *   |   30   |  995 |  1000  | 1965 |    *   |     *    |
```

Here are several examples of relationships that don't represent valid containments

#### Low quality alignment
```
| qseqid | sseqid | pident | length | mismatch | gapopen | qstart | qend | sstart | send | evalue | bitscore |
|--------|--------|--------|--------|----------|---------|--------|------|--------|------|--------|----------|
|    A   |    B   |  90.4  | 1000   |     *    |     *   |    1   | 1000 |  2000  | 3000 |    *   |     *    |
```

#### Insufficient "breadth" of alignment
```
| qseqid | sseqid | pident | length | mismatch | gapopen | qstart | qend | sstart | send | evalue | bitscore |
|--------|--------|--------|--------|----------|---------|--------|------|--------|------|--------|----------|
|    A   |    B   |  96.7  |  900   |     *    |     *   |   50   |  950 |  1050  | 1850 |    *   |     *    |
```

### Overlap
* [TODO] to be defined later

### Inner match 
* [TODO] get better name
* [TODO] to be defined later

### Interleaved/multi-matched
* [TODO] to be defined later
 
## Limitations

The task being benchmarked involves comparisons between **contigs** rather than individual reads.  Thus, both the query and the reference are assumed to be derived from assembled samples and represented as DNA strings that are relatively long (e.g., longer than 500 basepairs)

# Divide & Conquer Approach

For the codeathon, we divided the problem into three sub-problems.

* [Creating a "gold-standard" dataset](https://github.com/NCBI-Codeathons/psss-team2/wiki/2.-Creating-a-%22gold-standard%22-dataset)
* [Benchmarking code](https://github.com/NCBI-Codeathons/psss-team2/wiki/3.-Benchmarking-code)
* [Implementing solutions](https://github.com/NCBI-Codeathons/psss-team2/wiki/4.-Implementing-solutions)

For each sub-problem, we used a [tab-delimited data format](https://github.com/NCBI-Codeathons/psss-team2/wiki/Tab-delimited-representation-of-matches) to characterize containments. 