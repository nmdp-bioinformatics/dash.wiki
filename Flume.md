# Purpose
A simple workflow to generate research-grade consensus sequences from high-throughput (next-generation) DNA sequencing of individual or multiplexed, clonally-amplified genes representing the major histocompatibility complex (MHC), including HLA-A, -B, -C, -DQB1, -DPB1, and -DRB1 as well as KIR.<br>
<br>
**NON-CLINICAL RESEARCH USE ONLY**
# Scope
Flume is designed to enable processing of targeted HLA NGS with the intent of further open source development to allow processing of additional genomic regions such as ABO/Rh, other targeted gene systems, whole-exomes or whole-genomes with paired or unpaired data from multiple sequencing platforms (Sanger, Illumina, Pacific Biosciences, Oxford Nanopore, Ion Torrent, or combinations thereof) and diverse applications (research, donor recruitment typing, clinical diagnostics, etc). Where specific parameters, filtering criteria, software or hardware configurations appear to overfit the pipeline to targeted HLA NGS the NMDP will document and disclose as release notes.<br>
<br>
Flume represents what we consider to be a minimally viable workflow for generating consensus DNA sequence and interpretable alleles. Further details are provided below or you can get started with a [tutorial]([https://github.com/nmdp-bioinformatics/dash/wiki/Flume_Tutorial).
# Abstract
Due to the relatively low cost of NGS, use of this technology shifts efforts from data acquisition toward processing, analysis, and interpretation. Innumerable methods are available for these purposes, but several design patterns are common. Flume is an initial attempt to integrate necessary components into an automatable NGS processing workflow, which can be applied the MHC, a region that represents significant human genetic variation with broad research and clinical application.<br>
<br>
The workflow includes all necessary components for its execution, including IT infrastructure and hardware (cloud); development and test environment; application programming interfaces, tools and software; reference databases and documentation for producing HML from raw sequencing reads.
## Inputs
### Raw reads
Short sequencing reads in fastq format (Illumina platform). **Note: Other platforms, notably Pacific Biosciences-generated long reads, should be acceptable input; however, since data are pre-assembled on-instrument it is likely that the Assemble step (below) is unnecessary.**
### (Optional) Sample-specific molecular barcodes
Sequences required for sample-level demultiplexing.
### (Optional) Locus-level molecular barcodes
Genomic coordinates and lengths or sequences of targeted sequencing probes required for locus-level demultiplexing.
### GRCh38
Full human genomic reference sequence, properly indexed.
### IMGT-HLA
Reference sequence typed at various resolution for HLA and KIR genes.
## Outputs
## Environment
# Methods
## Preprocess
Raw DNA sequencing reads are split by sample into paired-files (if applicable). Depending on the target capture method, reads from disjoint sources may be separately processed in parallel.
## Assemble
With extra sequence context provided by many overlapping reads, alignment artifacts are reduced and sensitivity is improved for detecting certain genetic variation, especially short insertions and deletions (and complex combinations thereof) . This is an especially important feature for NGS pipelines used to detect genetic variation in highly polymorphic regions of the genome such as the MHC. Several assembly methods are available that broadly fit into two categories: prefix tree and De Bruijn graphs. For the current implementation of the pipeline NMDP is using prefix tree-based short sequence read assembly by progressive k-mer search and 3’ read extension (SSAKE).
## Align
Alignment provides aligned contigs global location and allele-level genetic variation with respect to a common human genome reference (3.1.4). Several alignment methods are available that vary with respect to speed and accuracy. For the current implementation of the pipeline NMDP uses Burrows-Wheeler alignment (BWA)  for long reads  (assembled contigs). Alignment-only processing is required to retain sequence information for non-overlapping (singleton) reads, which cannot be assembled. For this purpose the NMDP uses BWA optimized for detecting variation in low-complexity regions of the genome . Compressed files containing aligned reads or contigs are sorted and indexed.
## Filter
Filtering is an essential part of any data processing workflow; however, acceptance criteria and specific quality thresholds must be determined on an application-dependent, case-by-case basis. There is always a tradeoff between some measures of accuracy (sensitivity) and others (specificity and ambiguity) as well as processing speed (turnaround time). Under normal operating conditions, filtering criteria must be adjusted to optimize the pipeline and achieve satisfactory validation results for its intended purpose at an acceptable cost.<br>
<br>
Data processing errors may results from algorithm-specific artifact or other sample- or sub-sample-specific factors, such as aneuploidy or off-target capture or contamination. With high sequence coverage and digital output (individual reads) errors such these may be very infrequent but their effects—while possibly very small or negligible—can usually be [[measured]]. Certain strict filtering criteria are standard operating procedure because they increase accuracy without measureable impact to other performance metrics. These include, but are not limited to, the following:
### Merge overlapping contigs
Figure 1 illustrates two overlapping contigs with identical sequences that should be merged into a single contig during the normal assembly step. NMDP has developed filtering software that identifies strictly overlapping contigs and merges them.
### Apply consensus quality thresholds
Sometimes contigs only partially align to the human reference with significant sequence (usually flanking) that is soft-clipped. Additionally, contigs may be assembled from reads outside of the genomic regions of interest (ROI) due to off-target capture effects or contamination. Filtering may include, but is not limited to, the following:
#### Locus
#### Consensus sequence length
#### Consensus locus length
#### Breadth-of-coverage
#### Depth-of-coverage
## (Genotype)
In its current implementation the NMDP pipeline simply reformats aligned consensus sequences as VCF using mileup to aggregate all consensus sequences into a single file. At present, zygosity and phase-level is lost to facilitate gross, high-resolution benchmarking to independently verified alleles (3.7). With slight modification, individual aligned contigs can be reformatted (genotyped) separately thus preserving phase-level resolution.
## Interpret
Several methods for interpreting consensus DNA sequence are available.
### Cross-reference to IMGT-HLA
#### VCF representation
#### Allele equivalence
Calculation of equivalent insertion and deletion regions – Short reads are often aligned with gaps in either the read or reference sequence indicating the possible occurrence of short deletions or insertions, respectively. Gaps may not be positioned uniquely with respect to a given reference or consensus assembly sequence. Rather, a range of positions—known as the equivalent [equivalent insertion and deletion region](http://bioinformatics.oxfordjournals.org/content/26/6/722.long) (EIR) —may be required. [Improper representation is common](http://www.plosone.org/article/info%3Adoi%2F10.1371%2Fjournal.pone.0062803) in public databases  leading to misinterpretation and errors of considerable consequence, especially where data are patient-derived and genetic results are applied clinically. The following table and figure together illustrate differing representations and how they may be resolved using proper implementation of EIR.<br>
<br>
`chr6    32584700    G    1    .    0    .    .    chr6    32584700    .    G    G    .    PASS    SNP`<br>
`chr6    32584701    G    1    .    0    .    .    chr6    32584701    .    G    G    .    PASS    SNP`<br>
`chr6    32584702    A    1    .    0    .    .    chr6    32584702    .    A    A    .    PASS    SNP`<br>
`chr6    32584703    G    1    .+6CCTCCA    0    .    .    chr6    32584703    .    G    G    .    PASS    SNP`<br>
`chr6    32584704    C    1    .    0    .    .    chr6    32584704    .    C    C    .    PASS    SNP`<br>
`chr6    32584705    C    1    .    0    .    .    chr6    32584705    .    C    CTCCACC    .    PASS    INS`<br>
`chr6    32584706    C    1    .    0    .    .    chr6    32584706    .    C    C    .    PASS    SNP`<br>
`chr6    32584707    C    1    G    0    .    .    chr6    32584707    .    C    C    .    PASS    SNP`<br>
`chr6    32584708    A    1    .    0    .    .    chr6    32584708    .    A    A    .    PASS    SNP`<br>
<br>
Calculating the equivalent insertion and deletion region demonstrating how the first (query) from the table above can be rotated into the second (target). For a given reference sequence (or snippet) an insertion or deletion pattern can be rotated leftward or rightward as described in the algorithm above. In this case the beginning rotation is possible because the first letter in the insertion pattern matches the reference (C:C) whereby the insertion is moved right one position and the pattern is rotated (CCTCCA --> CTCCAC). In other words the first letter of the insertion 'C' replaces the reference 'C', which is appended to the pattern. The next rotation is possible because, again, the first letter in the (rotated) insertion pattern matches the reference (C:C). The insertion is moved right one more position and the pattern is rotated (CTCCAC --> TCCACC). The next rotation is not possible because the first letter in the insertion pattern does not match the reference (T:C) so the algorithm exits normally and the equivalent region for this insertion with respect to the reference is chr6:32584703-32584705.<br>
<br>
[[images/eir-calculation.png]]
### Assign nomenclature
Filtered, FASTA-formatted consensus sequences can be uploaded to an interpretation service provided by the NMDP:<br>
<br>
`curl -T <file.fastq> http://emmes-dev:8080/hla/api/rs/interp ; echo`<br>
<br>
Will produce combinations of possible allele assignments as a genotype list string
### (Transcribe) Translate and annotate de novo
cDNA sequences may be translated in silico into corresponding protein sequences. Further annotation (currently out of scope) may identify site-specific sequence conservation, nucleic- or amino-acid-level lesions likely to affect protein structure or (patho)physiological function. Many open source tools are available for this purpose.
# Further work
