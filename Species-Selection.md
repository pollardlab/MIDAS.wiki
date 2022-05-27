
### Output files

- Each column in the single-sample `species_profile.tsv` are merged across samples into a species-by-sample matrix, shown as following:

  - `species_marker_coverage.tsv`: species-by-sample _marker_coverage_ matrix: 
     ```
     species_id   SRR172902   SRR172903
     102337       3.926       28.484
     102506       0.951       4.983
     ```
  - `species_marker_read_counts.tsv`: species-by-sample _marker_read_counts_ matrix: 
     ```
     species_id   SRR172902   SRR172903
     102337       1565        4110
     102506       143         734
     ```
  - `species_relative_abundance.tsv`: species-by-sample _marker_relative_abundance_ matrix: 
     ```
     species_id   SRR172902   SRR172903
     102337       0.072       0.301
     102506       0.019       0.052
     ```
