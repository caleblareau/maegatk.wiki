## Should I use maegatk or mgatk?

We previously developed the [mgatk package](https://github.com/caleblareau/mgatk) for genotyping single-cell datasets. The key feature distinctly present in `maegatk` is the consensus collapsing of sequencing reads using [fgbio's CallMolecularConsensusRead](http://fulcrumgenomics.github.io/fgbio/tools/latest/CallMolecularConsensusReads.html). Thus, if you have multiple PCR duplicates per unique molecule (defined by position x UMI x cell), maegatk provides a unique processing workflow to determine the molecular consensus of bases across these duplicate sequencing reads. In contrast, `mgatk` utilizing [picard's MarkDuplicates](https://gatk.broadinstitute.org/hc/en-us/articles/360037052812-MarkDuplicates-Picard-), which selects the singular read with the best mean base quality, which may be suboptimal particularly with deep-sequencing data. Otherwise, the tools produce virtually identical results. One note: `mgatk` has a optimized workflow for large (>10,000 cells) datasets in the `tenx` mode. If you have exceptionally large datasets, mgatk may be the better tool for computational feasibility out-of-the-box. Otherwise, consider just pre-splitting your `.bam` file into smaller pieces. 

## What are the dependencies?

```
- java in the environment
- bwa in the environment
- bedtools in the environment
- freebayes in the environment for indel calling
- R and R packages data.table, Matrix, GenomicRanges, and SummarizedExperiment
```