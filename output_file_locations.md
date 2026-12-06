# Output File Locations

All generated analysis outputs are stored in the CLIMB project directory:

`/home/jovyan/rp1b-variant-analysis/`

## Part 1 – Simulation and variant calling

### Simulated reads
- `data/simulated/reads/Ecoli_mutated_reads.fastq`
- `data/simulated/reads/Plasmodium_mutated_reads.fastq`

### Mapping outputs
- `data/simulated/mapping/Ecoli.sorted.bam`
- `data/simulated/mapping/Ecoli.sorted.bam.bai`
- `data/simulated/mapping/Plasmodium.sorted.bam`
- `data/simulated/mapping/Plasmodium.sorted.bam.bai`

### Variant calls and truth sets
- `data/simulated/variants/Ecoli.bcftools.vcf.gz`
- `data/simulated/variants/Plasmodium.bcftools.vcf.gz`
- `data/simulated/variants/Ecoli.bcftools.vcf.gz.csi`
- `data/simulated/variants/Plasmodium.bcftools.vcf.gz.csi`
- `data/simulated/Ecoli_truth.csv`
- `data/simulated/Plasmodium_truth.csv`

## Part 2 – Variant-calling pipeline

### Simulated dataset
- `results/part2/bcftools/Ecoli_simulated.sorted.bam`
- `results/part2/snippy/`
- `results/part2/combined/simulated_combined.vcf.gz`

### Real E. coli dataset
- `results/part2/bcftools/Ecoli_real.sorted.bam`
- `results/part2/snippy/`
- `results/part2/combined/real_combined.vcf.gz`

The BAM and VCF index files are stored alongside their corresponding output files.

## Notes
The output files are stored on CLIMB and are not included in the GitHub repository. The notebooks and documentation describing the analysis are available in the GitHub repository.
