# -rp1b-task2-variant-analysis

# RP1B Task 2 – SNP and Indel Variant Analysis Pipeline

## Project overview

This project involved developing and evaluating a bioinformatics workflow for SNP and indel identification using simulated and real sequencing data.

The work was divided into two parts:

- **Part 1 – Mutation simulation and validation:** Development of a Python-based mutation simulator introducing 300 SNPs and 20 small indels into *E. coli* K-12 MG1655 and *Plasmodium falciparum* 3D7 reference genomes. Simulated reads were generated, mapped and analysed using Minimap2, Samtools and Bcftools. Variant calls were evaluated against known mutation truth sets.
- **Part 2 – Variant-calling pipeline:** Development of a pipeline integrating Minimap2, Samtools, Bcftools and Snippy. Calls from both variant callers were compared and combined into a single VCF, with confidence categories assigned according to caller support. The pipeline was tested using simulated and real paired-end *E. coli* sequencing data.

## Repository contents

| File | Description |
|---|---|
| `01_part1_simulation_with_markdown (1).ipynb` | Part 1 mutation simulation, read generation, mapping and variant validation |
| `02_part2_pipeline_clean (1).ipynb` | Part 2 two-caller variant analysis pipeline |
| `AI Statement.md` | Documentation of AI assistance and contributions |
| `bash_commands.md` | Command-line tools and commands used throughout the analysis |
| `output_file_locations.md` | Locations of computational outputs stored on CLIMB |
| `results_and_discussion.md` | Results, comparisons and discussion of pipeline performance |

## Tools and technologies

- Python
- Minimap2
- Samtools
- Bcftools
- Snippy
- Jupyter Notebook
- Git and GitHub

## Results and output files

The analysis generated simulated FASTQ files, sorted and indexed BAM files, individual variant-calling VCFs, combined VCFs and mutation truth sets.

**Computational outputs are stored on the CLIMB environment**, separately from this GitHub repository.

Project directory:

`/home/jovyan/rp1b-variant-analysis/`

The specific output file locations are documented in [`output_file_locations.md`](output_file_locations.md).

## Reproducibility and documentation

The Jupyter notebooks contain the Python implementations and computational workflows used for the analysis. The accompanying `bash_commands.md` documents the external bioinformatics tools invoked through Python and the additional commands executed in the CLIMB terminal.

Refer to [`results_and_discussion.md`](results_and_discussion.md) for the detailed findings and evaluation of the pipeline.
