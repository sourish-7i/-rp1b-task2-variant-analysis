# Results and Discussion

## 1. Part 1: Mutation simulation and variant-calling validation

### 1.1 Reference genomes and mutation simulation

The mutation simulator was applied to two reference genomes: *Escherichia coli* K-12 MG1655 and *Plasmodium falciparum* 3D7 chromosome 11. The reference sequences were inspected before mutation, and their lengths and GC contents were calculated.

| Property | *E. coli* K-12 MG1655 | *P. falciparum* 3D7 |
|---|---:|---:|
| Reference accession | NC_000913.3 | NC_037282.1 |
| Genome length | 4,641,652 bp | 2,038,340 bp |
| GC content | 50.79% | 18.99% |

For each genome, 300 SNPs and 20 small insertions or deletions (indels), ranging from 1–10 bp, were introduced. A truth set containing the simulated mutations was generated for subsequent validation.

| Mutation characteristic | *E. coli* | *P. falciparum* |
|---|---:|---:|
| SNPs introduced | 300 | 300 |
| Insertions | 9 | 7 |
| Deletions | 11 | 13 |
| Total indels | 20 | 20 |
| Total mutations | 320 | 320 |
| Change in genome length | -9 bp | -43 bp |
| Mutated genome length | 4,641,643 bp | 2,038,297 bp |

The resulting truth sets were saved as `Ecoli_truth.csv` and `Plasmodium_truth.csv`.

### 1.2 Simulated read generation and mapping

Perfect 100 bp sequencing reads were generated from each mutated genome at a nominal coverage of 30×.

| Metric | *E. coli* | *P. falciparum* |
|---|---:|---:|
| Number of reads generated | 1,392,493 | 611,490 |
| Read length | 100 bp | 100 bp |
| Target coverage | 30× | 30× |

The simulated reads were mapped against their respective original, unmutated reference genomes using Minimap2 with the short-read mapping preset. The resulting alignments were sorted and indexed using Samtools. Variant calling was subsequently performed using Bcftools.

### 1.3 Bcftools variant-calling results

The Bcftools results were compared with the mutations recorded in the truth sets.

| Variant category | *E. coli* | *P. falciparum* |
|---|---:|---:|
| Total VCF records | 314 | 320 |
| SNPs called | 294 | 299 |
| Indels called | 20 | 21 |

The total number of records was close to the number of mutations introduced in both genomes. However, the number of called variants alone does not establish whether individual calls correspond to the simulated mutations. This was assessed separately using the known truth sets.

### 1.4 SNP validation

SNP calls were compared against the known simulated SNPs to calculate true positives (TP), false positives (FP) and false negatives (FN).

| Validation metric | *E. coli* | *P. falciparum* |
|---|---:|---:|
| True positives | 294 | 299 |
| False positives | 0 | 0 |
| False negatives | 6 | 1 |
| Precision | 100% | 100% |
| Recall | 98.0% | 99.7% |

The SNP caller achieved 100% precision for both genomes, indicating that none of the reported SNP calls were classified as false positives by the validation procedure. Recall was also high, reaching 98.0% for *E. coli* and 99.7% for *P. falciparum*.

The six missed SNPs in *E. coli* and one missed SNP in *P. falciparum* account for the difference between perfect precision and slightly lower recall. Overall, these results indicate that Bcftools performed well when identifying simulated SNPs from the generated reads.

### 1.5 Indel validation

Indel validation was more challenging than SNP validation because indels can have different representations in VCF files, particularly due to the use of anchoring bases and differences in variant positioning.

For Part 1, indel calls were compared against the simulated truth set using a matching procedure that allowed a positional difference of up to 10 bp, provided that the indel type and inserted or deleted sequence were identical.

The resulting validation metrics were:

| Metric | *E. coli* | *P. falciparum* |
|---|---:|---:|
| True positives | 18 | 13 |
| False positives | 2 | 8 |
| False negatives | 2 | 7 |
| Precision | 90.0% | 61.9% |
| Recall | 90.0% | 65.0% |

The results indicate that indel detection was less consistent than SNP detection, particularly for *P. falciparum*. The lower precision and recall suggest that some simulated indels were either not recovered or could not be matched to the corresponding truth records using this procedure.

Indel validation is sensitive to the matching criteria used, as equivalent biological events can have different representations in VCF files. Therefore, these values should be interpreted as preliminary estimates based on the positional-tolerance matching approach.
---

## 2. Part 2: Development and evaluation of the variant-calling pipeline

### 2.1 Pipeline implementation

A Python-based workflow was developed to connect the read-mapping and variant-calling tools. The pipeline accepts sequencing reads and a reference genome, maps the reads using Minimap2, and prepares sorted and indexed BAM files using Samtools.

Two variant callers were incorporated:

- **Bcftools**, using its `mpileup` and `call` functionality.
- **Snippy**, using its variant-calling workflow.

Snippy calls were filtered using minimum quality, coverage and allele-fraction thresholds of 10, 10 and 0.9, respectively. The resulting VCF files were normalised against the reference genome using Bcftools.

A Python function was implemented to combine the normalised VCF records from both callers. Variants were compared using their chromosome, position, reference allele and alternate allele. The combined VCF records also contained information identifying which caller or callers supported each variant.

The workflow was evaluated using the simulated *E. coli* reads and subsequently applied to a real paired-end *E. coli* dataset.

### 2.2 Comparison of variant calls

The number of variants identified independently by each caller was first examined.

| Dataset | Bcftools calls | Snippy calls |
|---|---:|---:|
| Simulated *E. coli* | 314 | 310 |
| Real *E. coli* | 69,814 | 56,809 |

The agreement between the callers was assessed by comparing their shared and caller-specific variants.

#### Simulated dataset

| Comparison | Number of variants |
|---|---:|
| Shared by both callers | 310 |
| Bcftools only | 4 |
| Snippy only | 0 |
| Combined total | 314 |

The two callers showed very high agreement on the simulated dataset. All 310 Snippy calls were also identified by Bcftools, while Bcftools identified four additional variants.

#### Real dataset

| Comparison | Number of variants |
|---|---:|
| Shared by both callers | 47,783 |
| Bcftools only | 22,058 |
| Snippy only | 9,026 |
| Combined total | 78,867 |

A substantially larger difference was observed with the real dataset. Although 47,783 variants were shared, 22,058 calls were unique to Bcftools and 9,026 were unique to Snippy.

This indicates that the agreement observed with simulated reads did not fully translate to the real sequencing dataset. Differences in read characteristics, alignment evidence and variant representation may contribute to the disagreement.

### 2.3 Caller overlap and similarity

Jaccard similarity was calculated to quantify the agreement between the two callers. The overlap percentages for each caller were also calculated.

| Similarity metric | Simulated dataset | Real dataset |
|---|---:|---:|
| Jaccard similarity | 98.73% | 60.59% |
| Bcftools overlap | 98.73% | 68.42% |
| Snippy overlap | 100.00% | 84.11% |

The simulated dataset produced a Jaccard similarity of 98.73%, demonstrating near-complete agreement between the callers. In comparison, the real dataset produced a similarity of 60.59%.

The difference illustrates that caller agreement is dependent on the sequencing dataset and the characteristics of the resulting variant calls. The simulated reads provided a controlled dataset with known mutations, whereas the real reads introduced additional variation in the evidence available to each caller.

### 2.4 Variant composition in the real dataset

The variant composition reported by Bcftools and Snippy was examined using `bcftools stats`.

| Variant category | Bcftools | Snippy |
|---|---:|---:|
| SNPs | 69,259 | 47,773 |
| MNPs | 0 | 8,321 |
| Indels | 582 | 530 |
| Other | 0 | 185 |
| Total | 69,814 | 56,809 |

An important difference was the number of multi-nucleotide polymorphisms (MNPs) reported by Snippy. Bcftools reported no MNPs, whereas Snippy identified 8,321.

To investigate whether this difference reflected variant representation, the Snippy MNPs were expanded into individual SNPs before comparing the SNP calls.

| MNP and SNP comparison | Result |
|---|---:|
| Snippy MNPs | 8,321 |
| MNPs represented by Bcftools SNPs | 8,026 |
| Percentage represented | 96.45% |
| Snippy SNPs after MNP expansion | 67,889 |
| Shared SNPs after expansion | 66,630 |
| SNP Jaccard similarity after expansion | 94.49% |

After expanding the MNPs, the SNP-level Jaccard similarity increased to 94.49%. This was substantially higher than the initial overall Jaccard similarity of 60.59%.

The result suggests that a considerable proportion of the apparent disagreement was associated with how the callers represented nearby substitutions. A multi-nucleotide change represented as one MNP by Snippy may be represented as multiple individual SNPs by Bcftools. Comparing the raw VCF records without accounting for this difference can therefore underestimate the biological agreement between callers.

However, the expanded comparison does not establish that every corresponding call is correct. It demonstrates improved agreement after accounting for differences in variant representation.

### 2.5 Combined VCF generation and confidence scoring

The two caller outputs were combined into a single VCF for each dataset.

| Dataset | Combined variants |
|---|---:|
| Simulated *E. coli* | 314 |
| Real *E. coli* | 78,867 |

Each combined record was assigned a confidence category based on the number of callers supporting it.

- **High confidence:** the variant was identified by both Bcftools and Snippy.
- **Lower confidence:** the variant was identified by only one caller.

The distribution was:

| Confidence category | Simulated dataset | Real dataset |
|---|---:|---:|
| High confidence — both callers | 310 | 47,783 |
| Lower confidence — one caller | 4 | 31,084 |
| Total | 314 | 78,867 |

For the simulated dataset, 310 of the 314 combined variants were supported by both callers. For the real dataset, 47,783 of the 78,867 combined variants were supported by both callers.

The combined VCF therefore provides a consolidated record of the variants identified by either caller while retaining information about caller support. This makes it possible to distinguish variants supported by both methods from those identified by only one.

However, agreement between callers should not be interpreted as proof of accuracy. Both callers may share sources of error, and a variant identified by only one caller is not necessarily incorrect. The confidence categories are therefore relative measures of caller support rather than calibrated probabilities of variant correctness.

### 2.6 Validation of the simulated combined VCF

The combined simulated VCF was compared against the known *E. coli* mutation truth set to evaluate the performance of the pipeline.

#### SNP validation

| **Metric** | **Result** |
|---|---:|
| True positives | 294 |
| False positives | 0 |
| False negatives | 6 |
| Precision | 100% |
| Recall | 98% |

The combined pipeline retained the high SNP precision and recall observed in the earlier Bcftools validation.

#### Indel validation

For Part 2, an additional, stricter indel validation procedure was applied. Unlike the Part 1 approach, which allowed a positional difference of up to 10 bp when matching indels, this procedure required the position, indel type and inserted or deleted sequence to match exactly.

The results were:

| **Metric** | **Result** |
|---|---:|
| Exact indel matches | 13 |
| Unmatched calls | 7 |
| Unmatched truth indels | 7 |
| Precision | 65% |
| Recall | 65% |

The lower precision and recall compared with the earlier Part 1 results reflect the stricter matching criteria used here. Indel representation in VCF files, including anchoring and differences in positioning, can affect exact comparisons. Consequently, some biologically equivalent events may not be recognised as exact matches.

These values should therefore be interpreted as results of the exact-matching procedure rather than directly compared with the more permissive Part 1 estimates.

The simulated comparison also showed that the combined VCF contained 314 variants, of which 310 were supported by both callers and four were supported only by Bcftools. Since Snippy contributed no additional calls in this dataset, the combined output contained the same number of variants as the Bcftools call set.

---

## 3. Real *E. coli* dataset analysis

### 3.1 Read mapping

The pipeline was applied to a real paired-end *E. coli* sequencing dataset using the reference genome NC_000913.3.

The paired FASTQ files were:

- `SRR25083113_1.fastq.gz`
- `SRR25083113_2.fastq.gz`

Reads were mapped using Minimap2 2.31. The resulting BAM file was inspected using Samtools, and mapping statistics were obtained using `samtools flagstat`.

| Mapping metric | Result |
|---|---:|
| Total reads | 2,368,322 |
| Primary reads | 2,362,240 |
| Mapped reads | 1,781,282 |
| Mapping rate | 75.41% |
| Properly paired | 74.75% |
| Supplementary alignments | 6,082 |
| Singletons | 10,110 |
| Duplicates | 0 |

The mapping rate was 75.41%, indicating that approximately three-quarters of the reads mapped to the reference genome. The proportion of properly paired reads was 74.75%.

The mapping results demonstrate that the pipeline was able to process the real paired-end dataset and generate an alignment file suitable for downstream variant calling. However, the proportion of unmapped reads indicates that not all sequencing reads aligned to the selected reference. The available mapping statistics alone do not establish the reason for this.

### 3.2 Real-data variant calls

Bcftools identified 69,814 variants, while Snippy identified 56,809. Their combined VCF contained 78,867 unique records.

The difference between the individual call sets was substantial:

- 47,783 variants were shared.
- 22,058 were identified only by Bcftools.
- 9,026 were identified only by Snippy.

The real-data results therefore showed considerably more caller-specific variation than the simulated dataset.

Unlike the simulated analysis, the real dataset did not have a known mutation truth set. Consequently, precision and recall could not be calculated directly. Caller agreement and read-alignment inspection were instead used to investigate the reliability of selected calls.

### 3.3 Visual inspection using Samtools tview

To examine the read evidence supporting real-data variants, two representative positions were selected from the combined results:

| Category | Position | Reference allele | Alternate allele |
|---|---|---|---|
| Shared by both callers | NC_000913.3:1000179 | C | A |
| Bcftools only | NC_000913.3:1000259 | G | C |

The shared variant represented a high-confidence call under the caller-support scoring scheme, while the Bcftools-specific variant represented a lower-confidence call.

Both positions were inspected using `samtools tview` to examine the mapped reads around the variant sites.

This provided a visual method for examining the read alignments supporting individual calls. The selected examples demonstrated how variants from different confidence categories could be investigated directly in the BAM file. However, inspection of two positions is not sufficient to establish the accuracy of all high- and low-confidence calls. Caller agreement remains a useful prioritisation measure, but individual variants require examination of their supporting read evidence.

---

## 4. Overall Discussion

### 4.1 Performance on simulated data

The simulated datasets provided a controlled way to evaluate variant-calling performance because the mutations introduced into each reference genome were known in advance.

In Part 1, Bcftools achieved 100% precision for SNP detection in both *E. coli* and *P. falciparum*, with recall values of 98.0% and 99.7%, respectively. This indicates that the caller detected nearly all introduced SNPs without producing false-positive SNP calls under the validation procedure.

The Part 2 simulated comparison also demonstrated strong agreement between Bcftools and Snippy. Their Jaccard similarity was 98.73%, with 310 shared variants out of 314 combined records. All Snippy calls were also identified by Bcftools in this dataset.

The combined pipeline achieved 100% SNP precision and 98% recall against the simulated *E. coli* truth set. These results show that the pipeline could recover the majority of the introduced SNPs while maintaining a low false-positive rate.

Indel detection was less straightforward. The later exact-matching procedure produced preliminary precision and recall values of 65%. The discrepancy between the earlier and later matching results highlights the limitations of comparing indels using exact positions and sequences without fully accounting for their representation in VCF files.

### 4.2 Differences between simulated and real data

The most noticeable difference between the two datasets was the reduction in agreement between callers.

The simulated dataset produced a Jaccard similarity of 98.73%, whereas the real dataset produced 60.59%. This indicates that the two callers behaved more consistently when analysing the controlled simulated reads than when analysing the real sequencing data.

The real dataset also contained substantially more caller-specific variants. Bcftools identified 22,058 unique calls, while Snippy identified 9,026 unique calls.

Several factors may contribute to this difference, including sequencing-read characteristics, alignment differences, caller-specific algorithms, filtering thresholds and variant representation. The available results do not establish which factor contributed most strongly.

The real-data results therefore demonstrate why relying on a single caller may not provide a complete picture of the variants supported by a dataset.

### 4.3 The effect of MNP representation

The initial comparison of the real-data VCFs showed a Jaccard similarity of 60.59%. However, Snippy reported 8,321 MNPs, while Bcftools represented nearby substitutions as individual SNPs.

After expanding the Snippy MNPs into individual SNPs, the SNP-level Jaccard similarity increased to 94.49%.

This difference is important when comparing variant callers. A direct comparison of VCF records may classify equivalent sequence changes as different variants simply because the callers use different representations.

Normalisation and consistent variant decomposition are therefore important steps when combining or comparing variant-calling outputs. The increased SNP-level similarity suggests that much of the initial disagreement was related to representation, although it does not demonstrate complete equivalence or correctness of every call.

### 4.4 Evaluation of the combined VCF and confidence scoring

The combined VCF provides a practical way to retain variants identified by either caller while recording the level of support from the two methods.

For the simulated dataset, the combined VCF contained 314 variants, with 310 supported by both callers. Since all Snippy calls were shared with Bcftools, the combined set was identical in size to the Bcftools call set.

For the real dataset, the combined VCF contained 78,867 variants, including 47,783 shared calls and 31,084 caller-specific calls.

This approach provides more information than relying on either caller independently because it preserves the union of their calls and records their agreement. However, the larger combined set is not automatically more accurate. It includes calls that were not supported by the other caller, and the real dataset does not have a known truth set against which these additional variants can be validated.

The confidence score should therefore be interpreted as an indication of caller support rather than a direct measurement of biological correctness. A variant supported by both callers may be prioritised for further investigation, while a caller-specific variant may require closer examination rather than automatic rejection.

### 4.5 Limitations of the analysis

Several limitations should be considered when interpreting the results.

First, the simulated reads were generated as perfect reads, whereas real sequencing data contain characteristics that are not fully represented by the simulation. Consequently, the high agreement observed with simulated reads may not reflect the behaviour of the callers on more complex datasets.

Second, indel validation was affected by the exact-matching approach. VCF anchoring, normalisation and repetitive sequence contexts can complicate the comparison of indel events against the original truth set. The indel precision and recall values should therefore be treated as preliminary.

Third, the real dataset did not have an independent truth set. It was therefore possible to quantify caller agreement and examine selected variants, but not to calculate definitive precision and recall.

Finally, the `tview` assessment was limited to two representative variants. A broader evaluation would be needed to establish whether the confidence categories consistently correspond to stronger or weaker read-level evidence.

---

## 5. Conclusion

A two-part SNP and indel analysis workflow was developed and evaluated using simulated and real *E. coli* sequencing data, alongside a separate *P. falciparum* simulation in Part 1.

The Part 1 results demonstrated strong SNP-calling performance, with 100% precision and recall values of 98.0% for *E. coli* and 99.7% for *P. falciparum*. Indel validation was less consistent, highlighting the difficulties associated with comparing indel representations.

In Part 2, the pipeline successfully integrated Minimap2, Samtools, Bcftools and Snippy to produce individual and combined VCF outputs. The simulated dataset showed 98.73% caller agreement, while the real dataset showed 60.59% agreement before accounting for differences in MNP representation. Expanding Snippy MNPs into individual SNPs increased the SNP-level Jaccard similarity to 94.49%.

The combined VCF and caller-support scoring system provided a way to retain calls from both methods and distinguish shared variants from caller-specific ones. However, agreement between callers should be treated as supporting evidence rather than proof of correctness.

Overall, the results demonstrate that combining variant callers can provide a more comprehensive set of candidate variants and useful information about caller agreement. They also highlight the importance of variant normalisation, representation-aware comparison and validation against known truth sets when evaluating SNP and indel analysis pipelines.
