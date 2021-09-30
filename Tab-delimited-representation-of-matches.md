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

The gold standard output must include field 1-4,7-10, with the other fields optional. The benchmarked tool must include fields 1 and 2 with the other fields optional (i.e., it suffices to report a relationship exists between the contigs).

The files must only include the rows that correspond to valid matches between the contigs.