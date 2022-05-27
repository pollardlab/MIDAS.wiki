
# SNV Module: Population Single Nucleotide Variants Calling

## Single-Sample SNV Analysis

- Single-sample pileup for all the species in a prebuilt rep-genome database. 
  
  We presuppose users already followed the [database customization](https://github.com/czbiohub/MIDAS2.0/wiki/Data-customization#population-specific-species-panel) step, and have the prebuilt rep-genome database located at `${midas_outdir}/bt2_indexes`. 

   ```
   midas2 run_snps --sample_name ${sample_name} -1 ${R1} -2 ${R1} \
         --midasdb_name ${my_midasdb_name} --midasdb_dir ${my_midasdb_dir} \
          --prebuilt_bowtie2_indexes ${midas_output}/bt2_indexes/repgenome \
          --prebuilt_bowtie2_species ${midas_output}/bt2_indexes/repgenome.species \
          --select_threshold=-1 --num_cores 12 ${midas_output}
   ``` 

### Output files
   
## Population SNV Calling Analysis 

Having run the single-sample SNV steps for all the samples, users next can perform the population SNV analysis using the `merge_snps` command. `merge_snps` requires a TSV file (`${my_sample_list}`) listing the `sample_name` and single-sample root output directory `midas_outdir`. See [this page](https://github.com/czbiohub/MIDAS2.0/wiki/Common-Command-Line-Arguments#across-samples-analysis) for details.

### Sample commands

- Across-samples SNV calling using default filters.

   ```
   midas2 merge_snps --samples_list ${my_sample_list} --midasdb_name ${my_midasdb_name} --midasdb_dir ${my_midasdb_dir} --num_cores 32 ${midas_outdir}
   ```

- The species, samples, and sites filters, as well as the post-alignment filters can be customized with command-line options. For example, 

   - We can select species with horizontal coverage > 40%, vertical coverage > 3X and present in more than 30 relevant samples:

     ```
     --genome_coverage 0.4 --genome_depth 3 --sample_counts 30 
     ```

   - We can apply the following site selections: only consider site with minimal read depth >= 5, and maximal read depth <= 3 * _mean_coverage_, and the minimal allele frequency to call an allele present is 0.05. 

     ```
     --site_depth 5 --site_ratio 3 --snp_maf 0.05
     ```
   
   - We can only report populations SNV meeting the following criteria: bi-allelic, common population SNV (present in more than 80% of the population) from the protein coding genes based on accumulated sample counts. 
     ```
     --snp_type bi --snv_type common --site_prev 0.8 --locus_type CDS --snp_pooled_method prevalence 
     ```
   
   Now we can put all the above-mentioned filters in one `merge_snps` command:
  
   ```
   midas2 merge_snps --samples_list ${my_sample_list} \
        --midasdb_name ${my_midasdb_name} --midasdb_dir ${my_midasdb_dir} \
        --genome_coverage 0.4 --genome_depth 3 --sample_counts 30 \
        --site_depth 5 --site_ratio 3 --snp_maf 0.05 \
        --snp_type bi --snv_type common --site_prev 0.8 --locus_type CDS --snp_pooled_method prevalence \
        --num_cores 32 ${midas_outdir}
   ```

### Output files

- `snps_summary.tsv`: merged single-sample pileup summary for all the species in the restricted species profile. The reported columns _covered_bases_:_mean_coverage_ are the same with single-sample pileup summary.

   ```
   sample_name  species_id  genome_length  covered_bases  total_depth  aligned_reads  mapped_reads  fraction_covered  mean_coverage
   SRR172902    100122      2560878        2108551        10782066     248700         207047        0.823             5.113
   SRR172903    100122      2560878        2300193        39263110     1180505        820736        0.898             17.069
   ```
   - _sample_name_: unique sample name
   - _species_id_: six-digit species id

- `{species_id}.snps_info.tsv.lz4`: per species SNV metadata.  

   ```
   site_id                             major_allele  minor_allele  sample_counts  snp_type  rc_A  rc_C  rc_G  rc_T  sc_A  sc_C  sc_G  sc_T  locus_type  gene_id           site_type  amino_acids
   gnl|Prokka|UHGG000587_14|34360|A    A             C              2             bi        26    10    0     0     2     2     0     0     CDS         UHGG000587_02083  4D         T,T,T,T
   gnl|Prokka|UHGG000587_11|83994|T    G             T              2             bi        0     0     11    45    0     0     2     2     IGR         None              None       None
   ```
   - _site_id_: unique site id, composed of f"{ref_id}|{ref_pos}|{ref_allele}"
   - _major_allele_: most common/prevalent allele in metagenomes
   - _minor_allele_: second most common/prevalent allele in metagenomes
   - _sample_counts_: number of relevant samples where metagenomes is found
   - _snp_type_: the number of alleles observed at site (mono,bi,tri,quad)
   - _rc_A_: accumulated read counts of A allele in metagenomes
   - _rc_C_: accumulated read counts of C allele in metagenomes
   - _rc_G_: accumulated read counts of G allele in metagenomes
   - _rc_T_: accumulated read counts of T allele in metagenomes
   - _sc_A_: accumulated sample counts of A allele in metagenomes
   - _sc_C_: accumulated sample counts of C allele in metagenomes
   - _sc_G_: accumulated sample counts of G allele in metagenomes
   - _sc_T_: accumulated sample counts of T allele in metagenomes
   - _locus_type_: CDS (site in coding gene), RNA (site in non-coding gene), IGR (site in intergenic region)
   - _gene_id_: gene identified if locus type is CDS, or RNA
   - _site_type_: indicates degeneracy: 1D, 2D, 3D, 4D
   - _amino_acids_: amino acids encoded by 4 possible alleles

- `{species_id}.snps_freq.tsv.lz4`: per species site-by-sample allele frequency matrix of **population minor allele**.

  ```
  site_id                             SRR172902   SRR172903
  gnl|Prokka|UHGG000587_11|83994|T    0.692       0.837
  gnl|Prokka|UHGG000587_14|34360|A    0.300       0.269
  ```

- `{species_id}.snps_depth.tsv.lz4`: per species site-by-sample site depth matrix. **Only** accounts for the alleles matching the population major and/or minor allele.

  ```
  site_id                             SRR172902   SRR172903
  gnl|Prokka|UHGG000587_11|83994|T    13          43
  gnl|Prokka|UHGG000587_14|34360|A    10          26
  ```

