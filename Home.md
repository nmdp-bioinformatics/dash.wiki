[[images/Hackathon_SaveTheDate.png]] 
**_Data Standards Hackathon - developing a new way to exchange NGS data for HLA and KIR_**

**_September 26 & 27, 2014_**
Immediately following the [FDA Public Workshop: Next-Generation Sequencing Standards](http://www.fda.gov/ScienceResearch/SpecialTopics/RegulatoryScience/ucm389561.htm). The FDA workshop is focused on next-generation sequencing (NGS) technology, data formats standardization and promotion of interoperability protocols.


***

## Goal

The goal of the hackathon is to:
* have implementers work to integrate a toolset with the various NGS systems and analysis software packages currently in use.

Hackathon attendees should be prepared to provide feedback on:
* how well the tools work together,
* how they work with extant NGS software and standards,
* elements that need fixing (and fix them),
* additional elements required to qualify as a MIBBI.

The hackathon’s success will be measured by our ability to achieve interoperability for the community and a vetted MIRING and HML 1.0. 

## Toolset
The toolset includes:
* [HML 1.0](https://github.com/nmdp-bioinformatics/dash/wiki/HML)
* HML 1.0, an XML implementation of the MIRING data/metadata guidelines
    * [HML Home Page](https://bioinformatics.bethematchclinical.org/HLA-Resources/HML/)
    * [0.9.3 schema and examples](https://bioinformatics.bethematchclinical.org/WorkArea/DownloadAsset.aspx?id=11162) 
Note: This is a draft for comment only. It is still in development and not yet usable for submitting data to NMDP.
    * Documentation (PDF)
* Public resources
    * [NCBI Genetic Test Registry](http://www.ncbi.nlm.nih.gov/gtr/)
    * [NCBI Sequence Read Archive](http://www.ncbi.nlm.nih.gov/sra)
    * [GL Service](http://gl.nmdp.org)
        * [google code project](https://code.google.com/p/genotype-list/)
    * etc
* Raw NGS data (FASTQ) for multiple platforms
    * HLA data registered in SRA 
* An assembly-based pipeline for processing short sequencing reads into industry-standard file formats (e.g., FASTA, BAM, and VCF)
* Open source APIs enabling cross-format interoperability (e.g. VCF-to-HML)
* The IT infrastructure necessary to develop and test code quickly (hack without looking back)
* Public databases (e.g. IMGT/HLA, 1000 Genomes)