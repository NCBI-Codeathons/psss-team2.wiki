In order to benchmark tools in how well they identify containments, we must have a dataset where we know the "ground truth". 

This is difficult when trying to generate and test tools that work on a large scale, and when complex, real life datasets do not have a known truth. 

To tackle this problem, we used [marine and human gut metagenomic datasets](https://github.com/NCBI-Codeathons/psss-datasets) provided by NCBI. We developed three "gold-standards".

1. **30 Marine Metagenomes from NMDC**. We defined the sample nmdc:mga04781 as the query sample and the remaining samples as the reference database. Only contigs >= 500 bp were used in the searches. Containments were identified using BLAST, mmseqs2, and synteny maps. The results of using BLASTn for the search were treated as the gold standard.

2. **30 Marine + 55 Human Gut Metagenomes from NMDC**. We defined the sample nmdc:mga04781 as the query sample and the remaining samples as the reference database. Only contigs >= 500 bp were used in the searches. Containments were identified using BLAST, mmseqs2, and synteny maps. The results of using BLASTn for the search were treated as the gold standard.

3. **Stool microbiomes from Sharon et al. paper**. A time series of 17 fecal samples from a single premature infant (PMID22936250, SRA052203). Only contigs >= 500 bp were used in the searches. Containments were identified using all vs all alignments to obtain precision and recall values on BLAST, Dashing, MiniMap2 and MashMap. The results of using BLASTn for the search were treated as the gold standard.



