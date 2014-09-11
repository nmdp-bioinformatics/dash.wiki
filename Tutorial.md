This tutorial assumes you have an Amazon Web Services account registered with the NMDP. This will grant you access to a public machine image with all the data, tools, and compute infrastructure you need to proceed. If you do not have these things, go [here](https://github.com/nmdp-bioinformatics/dash/wiki/Tool-access) first.
# Get the code
`git clone git@puppet.nmdp-br.aws:/parallel_genomic.git`<br>
<br>
Will create a local clone (working copy) of the GitHub repository, which contains several shell scripts for parallel execution of pipeline components.
# View the sample data
Public sample data from the [sequence read archive](http://www.ncbi.nlm.nih.gov/sra) are provided here:<br>
<br>
`/mnt/common/data/incoming/nmdp/Proposed_Hackathon_Dataset/DRP000941/`<br>
<br>
Each file (73 total) contains phased NGS data for 6-locus HLA published by [Hosomichi](http://www.ncbi.nlm.nih.gov/pubmed/?term=Phase-defined+complete+sequencing+of+the+HLA+genes+by+next-generation+sequencing) et al, 2013. The files must be decompressed from SRA format to FASTQ before processing. SRA provides tools for this purpose. The decompressed data are also provided in the fastq/ directory.
# Run the pipeline
From within DRP000941/:<br>
<br>
`bash /mnt/scratch/janderson/parallel_genomic/splitter.bash/splitter.bash fastq/`<br>
# Interpret and validate the results
Clinical interpretation of HLA DNA sequence for transplantation is typically confined to the antigen recognition sites (ARS), which correspond to exons 2 and 3 or exon 2 of class I and class II HLA genes, respectively. The NMDP's interpretation service currently requires consensus sequences that are trimmed of sequence representing other structural elements (non-ARS exons, introns, promoters and other untranslated regions). We will use HLA-A results for a single homozygous sample DRR003809 (DKB) for illustrative purposes. The first step is to filter contigs by region, in this case exons 2 and 3 of HLA-A:<br>
<br>
`groovy -classpath /mnt/scratch/caleb/ngs-feature-1.0-SNAPSHOT/lib/ngs-feature-1.2-SNAPSHOT.jar:/mnt/scratch/caleb/ngs-tools-1.0-SNAPSHOT/lib/biojava.jar:/mnt/scratch/caleb/ngs-tools-1.0-SNAPSHOT/lib/picard-1.102.0.jar:/mnt/scratch/caleb/ngs-tools-1.0-SNAPSHOT/lib/guava-17.0.jar:/mnt/scratch/caleb/ngs-variant-1.0-SNAPSHOT/lib/ngs-variant-1.2-SNAPSHOT.jar /mnt/scratch/caleb/splice-bam.groovy -i final/DRR003809_1.fastq.contigs.bwa.sorted.bam -x ~/regions/clinical-exons/hla-a.txt -g HLA-A -m -b 0.5 > DKB.fasta`<br>
The parameters are as follows:
. -classpath includes required Java dependencies<br>
. -i is the input aligned, consensus sequences<br>
. -x is the filter regions, in this case exons 2 and 3 of HLA-A<br>
. -g is a passthrough parameter that is used for FASTA headers<br>
. -m enforces strict merging of consensus contigs<br>
. -b is the minimum breadth-of-coverage filter<br>
You may validate that the consensus sequences were correctly filtered by uploading to the [UCSC genome browser](http://genome.ucsc.edu/cgi-bin/hgGateway?hgsid=369426855_TLonAdJRBcjX9SeT3WfVfc5lxUB8):

<br>
Finally, use the NMDP's interpretation service to assign nomenclature on the command-line. A simple web-interface is also available (not shown):<br>
<br>
`curl -T DKB.fasta http://interp.b12x.org/hla/api/rs/interp | awk '{split($0,a,"|"); print a[1]}'`<br>
<br>
The awk command limits output to the first assigned allele, resulting in:<br>
<br>
`  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current`<br>
`                                 Dload  Upload   Total   Spent    Left  Speed`<br>
`100  830k    0  829k  100   738   146k    130  0:00:05  0:00:05 --:--:--  230k`<br>
`A*23:01:01+A*24:02:01:01`<br>
<br>
Consistent with the known typing for cell line [DKB](http://www.sigmaaldrich.com/catalog/product/sigma/88052074?lang=en&region=US).
# Create an HML message