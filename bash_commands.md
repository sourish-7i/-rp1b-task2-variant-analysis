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

# Part 2 – Command-line Tools Invoked Through Python

**Important:** The Part 2 workflow was executed from a Jupyter Notebook using Python's `subprocess` module. The commands below document the command-line tools invoked by the Python code. They are not a record of commands typed into the terminal.

## 1. Mapping simulated E. coli reads

Minimap2 was used to map the simulated single-end reads against the original E. coli reference. Samtools sorted and indexed the resulting BAM file.

**Command invoked through Python:**

```bash
minimap2 -ax sr {reference} {simulated_reads} | samtools sort -o {simulated_bam}

samtools index {simulated_bam}
```

## 2. Bcftools variant calling – simulated data

Bcftools mpileup and bcftools call were used to identify variants from the simulated-read alignments. The resulting VCF was compressed and indexed.

**Commands invoked through Python:**

```bash
bcftools mpileup -Ou -f {reference} {simulated_bam} | bcftools call -mv -Oz -o {simulated_vcf}

bcftools index {simulated_vcf}

bcftools stats {simulated_vcf}
```

## 3. Snippy compatibility preparation

Before running Snippy, a local copy of the installed executable was created under the project's `scripts/` directory.

Python was used to:
- Copy and modify the Snippy executable to address the BWA read-group formatting issue.
- Create a Python 3-compatible replacement for `fasta_generate_regions.py`.
- Create a local `vcffirstheader` helper.
- Add Snippy's bundled helper directory and project scripts directory to the system PATH.
- Link the installed `snippy-vcf_filter` and `snippy-vcf_to_tab` utilities into the project.

These operations were performed directly in Python; they were not separate terminal commands.

## 4. Snippy variant calling – simulated data

Snippy was run on the simulated single-end reads using the original reference.

**Command invoked through Python:**

```bash
{local_snippy} --ref {reference} --se {simulated_reads} --outdir {snippy_sim_dir} --cpus 2 --force
```

The raw VCF was filtered using the following thresholds:

```bash
{local_filter} --minqual 10 --mincov 10 --minfrac 0.9 {raw_vcf}
```

The filtered VCF was then compressed and indexed:

```bash
bgzip -c {sim_final_vcf}

tabix -f -p vcf {sim_compressed_vcf}
```

Snippy's tabular report was also generated using the `snippy-vcf_to_tab` helper.

## 5. Mapping real paired-end E. coli reads

The supplied paired-end reads were mapped against the original reference using Minimap2. Samtools sorted and indexed the resulting BAM file.

**Command invoked through Python:**

```bash
minimap2 -ax sr -t 2 {reference} {read1} {read2} | samtools sort -@ 2 -o {real_bam} -

samtools index {real_bam}
```

## 6. Bcftools variant calling – real data

Bcftools mpileup and bcftools call were used to generate a VCF from the real-data BAM file.

**Commands invoked through Python:**

```bash
bcftools mpileup -f {reference} -Ou {real_bam} | bcftools call -mv -Oz -o {real_vcf}

bcftools index {real_vcf}
```

## 7. Snippy variant calling – real data

Snippy was run on the supplied paired-end reads.

**Command invoked through Python:**

```bash
{local_snippy} --ref {reference} --pe1 {read1} --pe2 {read2} --outdir {snippy_real_dir} --cpus 2 --force
```

The filtered VCF was copied, compressed using bgzip and indexed using tabix. A tabular report was also generated using Snippy's helper utility.

## 8. VCF normalisation

All four VCF files (simulated bcftools, simulated Snippy, real bcftools and real Snippy) were normalised against the same E. coli reference.

**Command invoked through Python:**

```bash
bcftools norm -f {reference} -m -any -Oz -o {output_vcf} {input_vcf}

bcftools index -f {output_vcf}
```

This allowed variants to be represented consistently before comparing the callers.

## 9. Comparing and combining variant calls

The normalised VCF files were queried using `bcftools query` to extract chromosome, position, reference allele and alternate allele.

**Command invoked through Python:**

```bash
bcftools query -f "%CHROM\t%POS\t%REF\t%ALT\n" {vcf_path}
```

Python sets were then used to identify:
- Variants shared by both callers.
- Variants reported only by bcftools.
- Variants reported only by Snippy.

A Python function was implemented to combine the two callers' VCF records into a single VCF for each dataset.

Two INFO fields were added:

| Field | Description |
|---|---|
| `SUPPORT` | Number of callers supporting the variant |
| `CALLER` | Identifies the supporting caller(s) |

The support score was assigned as follows:

- `SUPPORT=2`: Both callers reported the variant.
- `SUPPORT=1`: Only one caller reported the variant.

The combined VCFs were compressed using bgzip and indexed using tabix.

## 10. Validation and confidence assessment

The combined simulated VCF was compared against the known mutation truth set using Python.

True positives, false positives and false negatives were calculated to determine SNP precision and recall. Indel comparisons were also performed.

The real-data caller agreement was assessed using shared and caller-specific variant sets.

## 11. Visual inspection using Samtools tview

Selected real-data variants were inspected using Samtools tview to compare read alignments around a variant supported by both callers and a bcftools-only variant.

**Command invoked through Python:**

```bash
samtools tview -d T -p {chrom}:{pos} {bam} {reference}
```

The visual inspection was used to assess whether the read alignments supported the assigned caller-agreement confidence scores.

## 12. Real-data mapping statistics

After mapping and indexing the real E. coli BAM file, mapping statistics were obtained using Samtools.

**Command executed in the CLIMB terminal:**

```bash
samtools flagstat results/part2/bcftools/Ecoli_real.sorted.bam
```

The output was used to record the total number of reads, mapped reads, mapping rate, properly paired reads, supplementary alignments and singletons.

---

**Implementation note:** Variant comparison, VCF combination, support-score assignment and precision/recall calculations were implemented in Python. The command snippets above describe the external tools called by the notebook, with file paths represented by the Python variables used in the implementation.
