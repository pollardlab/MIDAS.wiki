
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
