# Variant Calling Pipeline (SARS-CoV-2)

A small, beginner-friendly project that finds **genetic differences (variants)** between a virus sample and a reference genome, using standard Linux bioinformatics tools.

## What is this project about?

Every virus sample has tiny differences in its DNA/RNA compared to the "standard" (reference) genome. Finding these differences is called **variant calling**. It is used to track mutations, study how viruses change, and in many other genomics applications.

In this project I:
1. Took raw sequencing reads of a SARS-CoV-2 (coronavirus) sample
2. Matched (aligned) them to the SARS-CoV-2 reference genome
3. Found the positions where the sample differs from the reference

## Data used

| Item | Details |
|------|---------|
| Reads | SRR11542244, Illumina iSeq 100, paired-end, from ENA (public data) |
| Reference genome | MN908947.3 (SARS-CoV-2 Wuhan-Hu-1), about 30,000 bases |

Raw data files are not uploaded here because they are large. They can be downloaded from ENA using the accession numbers above.

## Tools used

| Tool | Version | What it does |
|------|---------|--------------|
| BWA | 0.7.19 | Aligns reads to the reference genome |
| samtools | 1.22.1 | Sorts, indexes and summarizes alignments |
| bcftools | 1.22 | Calls and filters variants |

## Pipeline steps

1. **Index the reference** so BWA can search it quickly
2. **Align reads** to the reference (output: SAM file)
3. **Sort and index** the alignment (output: sorted BAM file)
4. **Check alignment quality** with samtools flagstat
5. **Call variants** with bcftools (output: VCF file)
6. **Filter variants** to keep only reliable ones (quality at least 30, read depth at least 10)

## How to run it

    bwa index data/reference.fasta
    bwa mem -t 2 data/reference.fasta data/SRR11542244_1.fastq.gz data/SRR11542244_2.fastq.gz > results/aligned.sam
    samtools sort -o results/aligned.sorted.bam results/aligned.sam
    samtools index results/aligned.sorted.bam
    samtools flagstat results/aligned.sorted.bam
    bcftools mpileup -f data/reference.fasta results/aligned.sorted.bam | bcftools call -mv -Ov -o results/variants.vcf
    bcftools filter -i 'QUAL>=30 && DP>=10' results/variants.vcf -o results/variants.filtered.vcf

## Results

- Total reads (primary): about 1.47 million
- Reads mapped to the reference: about 34% (about 380,000 reads)
- Properly paired reads: about 25.7%
- Variants found: **19 raw variants**, **12 after filtering**

## What do these results mean?

- Only about 34% of reads matched the virus genome. The rest are most likely from the host (human) or other sources, and some reads have low quality (see my ngs-quality-control project, where average base quality was low).
- Even so, about 380,000 reads cover a genome of only 30,000 bases, which is enough to call variants.
- The 12 filtered variants are the ones I trust more. The other 7 were removed because of low quality or low read depth.

## Output files

| File | Meaning |
|------|---------|
| results/variants.vcf | All variants found (raw) |
| results/variants.filtered.vcf | Variants after filtering |

## Limitations and future improvements

- bcftools treated the sample as diploid (two copies of each gene), but viruses are haploid. Re-running with the option --ploidy 1 would be more correct.
- Quality trimming of reads (for example with fastp) before alignment could improve the mapping rate.
- Variants were not annotated (for example, which gene is affected). Tools like SnpEff can do this.

## Author

Vaishnavi Singoju, Bioinformatics Engineering student
