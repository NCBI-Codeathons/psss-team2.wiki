# Introduction

This project contains code for evaluating the performance and accuracy of tools for identifying the similarity between one or more query contigs and a "reference" collection of metagenomic samples.

In the initial implementation, the focus is solely on containment relationships.

## Problem Definition
For the purposes of this application, we define a "match" between two contigs as one of the following cases:

### Containment
Given contigs A of length lenA and B of length lenB, we say that A and B have a containment relationship if an alignment exists between A and B that has higher than 95% identity within the aligned region, and that covers more than 95% of the length of the shortest contig. 

A containment should be reported irrespective of whether the query is the longer or the shorter among the contigs in the containment.  

Assume the length of contig A is 1000 bp and the length of contig B is 10000, the following are examples of valid containment relationships.

[TODO - include several examples of tab-delimited output for correct and incorrect matches]
[TODO - all of A included]
[TODO - < 5% of A mismatches at one or both ends]

Here are several examples of relationships that don't represent valid containments
[TODO - alignment < 95% ]
[TODO - < 95% of A matches with mismatches at one or both ends]

### Overlap
[TODO] to be defined later

### Inner match [TODO - get better name]
[TODO] to be defined later

## Limitations
The task being benchmarked involves comparisons between **contigs** rather than individual reads.  Thus, both the query and the reference are assumed to be derived from assembled samples and represented as DNA strings that are relatively long (e.g., longer than 500 basepairs)

## Tab-delimited representation of matches

In all analyses, we are using a modified version of the BLAST tabular output (`--outfmt 6`) to identify and characterize containments. BLAST outputs the following fields, separated by `TAB` characters:

   1. **qseqid**:
      query sequence id

   2. **sseqid**:      
      reference sequence id

   3. **pident**:
      percentage of identical matches within the aligned region

   4. **length**:      
      alignment length

   5. **mismatch**:    
      number of mismatches

   6. **gapopen**:     
      number of gap openings

   7. **qstart**:
      start of alignment in query (1-based)

   8. **qend**:
       end of alignment in query (1-based/inclusive)

   9. **sstart**:      
       start of alignment in reference sequence (1-based)

   10. **send**:        
       end of alignment in subject (1-based/inclusive)

   11. **evalue**:      
       expect value

   12. **bitscore**:    
       bit score

The files must only include the rows that correspond to valid matches between the contigs.

# Divide & Conquer

For the codeathon, we divided the problem into three sub-problems.

* [Creating a "gold-standard" dataset](https://github.com/NCBI-Codeathons/psss-team2/wiki/2.-Creating-a-%22gold-standard%22-dataset)
* [Benchmarking code](https://github.com/NCBI-Codeathons/psss-team2/wiki/3.-Benchmarking-code)
* [Implementing solutions](https://github.com/NCBI-Codeathons/psss-team2/wiki/4.-Implementing-solutions)
