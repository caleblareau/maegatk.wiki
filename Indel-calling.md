## Step 1- normal maegatk execution
After successfully running `maegatk` with the `-qc` flag, all quality-controlled per-cell bam files will be retained in the output folder. 

## Step 2- indel calling
`maegatk-indel` can be called on the folder containing all per-cell bam files to call indels for each cell. Under the hood, `maegatk-indel` calls [freebayes](https://github.com/freebayes/freebayes) on each bam file to generate a vcf file. It then collects indel information from all per-cell vcf files and merges them into the final `indel_summary.csv` file in the user-specified output directory. User can run `maegatk-indel` with `-k` flag to keep the intermediate vcf files, which by default will be removed after execution. The `-m` option specifies minimal number of reads in each cell required to support an indel, which by default is 5 and passed to freebayes.

## Step 3- output interpretation
In the output `indel_summary.csv` file, each row corresponds to a cell/indel combination and contains information specific to that combination. The quality score comes from freebayes.