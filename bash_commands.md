# Part 1 – Bash Commands

## 1. Read mapping using Minimap2

Maps simulated reads against the original reference genomes and sort the resulting alignments using Samtools.

```bash
minimap2 -ax sr /home/jovyan/rp1b-variant-analysis/data/reference/EcoliK12-MG1655.fasta /home/jovyan/rp1b-variant-analysis/data/simulated/reads/Ecoli_mutated_reads.fastq | samtools sort -o /home/jovyan/rp1b-variant-analysis/data/simulated/mapping/Ecoli.sorted.bam

minimap2 -ax sr /home/jovyan/rp1b-variant-analysis/data/reference/NC_037282.1.fasta /home/jovyan/rp1b-variant-analysis/data/simulated/reads/Plasmodium_mutated_reads.fastq | samtools sort -o /home/jovyan/rp1b-variant-analysis/data/simulated/mapping/Plasmodium.sorted.bam
```

## 2. Index BAM files

```bash
samtools index /home/jovyan/rp1b-variant-analysis/data/simulated/mapping/Ecoli.sorted.bam

samtools index /home/jovyan/rp1b-variant-analysis/data/simulated/mapping/Plasmodium.sorted.bam
```

## 3. Variant calling using bcftools

Runs mpileup followed by variant calling for each genome.

```bash
bcftools mpileup -Ou -f /home/jovyan/rp1b-variant-analysis/data/reference/EcoliK12-MG1655.fasta /home/jovyan/rp1b-variant-analysis/data/simulated/mapping/Ecoli.sorted.bam | bcftools call -mv -Oz -o /home/jovyan/rp1b-variant-analysis/data/simulated/variants/Ecoli.bcftools.vcf.gz

bcftools mpileup -Ou -f /home/jovyan/rp1b-variant-analysis/data/reference/NC_037282.1.fasta /home/jovyan/rp1b-variant-analysis/data/simulated/mapping/Plasmodium.sorted.bam | bcftools call -mv -Oz -o /home/jovyan/rp1b-variant-analysis/data/simulated/variants/Plasmodium.bcftools.vcf.gz
```

## 4. Index VCF files

```bash
bcftools index /home/jovyan/rp1b-variant-analysis/data/simulated/variants/Ecoli.bcftools.vcf.gz

bcftools index /home/jovyan/rp1b-variant-analysis/data/simulated/variants/Plasmodium.bcftools.vcf.gz
```

## 5. Generate variant statistics

```bash
bcftools stats /home/jovyan/rp1b-variant-analysis/data/simulated/variants/Ecoli.bcftools.vcf.gz

bcftools stats /home/jovyan/rp1b-variant-analysis/data/simulated/variants/Plasmodium.bcftools.vcf.gz
```

---

*Note: Mutation generation, truth-file creation, read simulation and precision/recall calculations were implemented and executed in Python notebook cells.*
