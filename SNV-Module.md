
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

   