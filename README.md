# Variant Calling Pipeline (BWA + samtools + bcftools)

Variant calling on Illumina paired-end reads aligned to the SARS-CoV-2 reference genome, using Linux (WSL Ubuntu).

## Dataset
- Reads: SRR11542244 (SARS-CoV-2, Illumina iSeq 100, paired-end) from ENA
- Reference: MN908947.3 (SARS-CoV-2 Wuhan-Hu-1, same sequence as NC_045512.2), about 30 kb
- Raw data is not uploaded to this repo

## Tools
- BWA 0.7.19
- samtools 1.22.1
- bcftools 1.22

## Workflow
1. Index the reference genome (bwa index)
2. Align reads to the reference (bwa mem)
3. Sort and index the alignment (samtools sort, samtools index)
4. Check alignment statistics (samtools flagstat)
5. Call variants (bcftools mpileup | bcftools call)
6. Filter variants (QUAL >= 30 and DP >= 10)

## Folder structure
- data/ : reads and reference (ignored by git)
- results/variants.vcf : raw variants
- results/variants.filtered.vcf : filtered variants

## Key findings
- About 34% of reads mapped to the reference (about 25.7% properly paired). The rest are likely host or other-origin reads, plus low-quality reads (mean Phred about 15-18, see my ngs-quality-control project).
- 19 raw variants were called; 12 passed the filter.

## Limitations
- bcftools assumed diploid sites by default, but the virus is haploid. Re-running with --ploidy 1 would be more appropriate.
- Low mapping rate and low base quality mean variants should be validated, ideally after quality trimming.
