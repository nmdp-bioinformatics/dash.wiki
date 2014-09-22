## HML Examples
### NGS examples
| Locus | Method | Interpretation<br />Format | HML | Other info | 
| ----- | ------ | --------------------- | ------- | ------- |
| A<br />B | NGS<br />Sanger | GL String  | [0.9.5](https://github.com/nmdp-bioinformatics/hml/blob/0.9.5/spec/hml/0.9.5/hml_0_9_5-example1-classI-AB-ngs-sanger.xml) | NGS used for HLA-A<br />Sanger used for HLA-B  |
| A<br />B | NGS<br />Sanger | GL Resource  | [0.9.5](https://github.com/nmdp-bioinformatics/hml/blob/0.9.5/spec/hml/0.9.5/hml_0_9_5-example0-gl-resource.xml) | Same as above, except format for interpretation is GL Resource instead of GL String. This is an example of why GL Resource shouldn't be used.  |
| DRB1 | NGS | GL String  | [0.9.5](https://github.com/nmdp-bioinformatics/hml/blob/0.9.5/spec/hml/0.9.5/hml_0_9_5-example2-classII-DRB1-ngs.xml) |  |

### Examples of older technologies in HML 0.95 
| Locus | Method | Interpretation<br />Format | HML | Other info | 
| ----- | ------ | --------------------- | ------- | ------- |
| A<br />B<br />C |  | Haploid | [0.9.5](https://github.com/nmdp-bioinformatics/hml/blob/0.9.5/spec/hml/0.9.5/hml_0_9_5-example3-nointerp.xml) | three samples; no primary data or interpretation<br /><br />_Note: while the schema shows that at least one typing-method is required, typing-method is an abstract type that requires a choice. In this case the choice is none. Yes, it can be confusing._  |
| DRB1<br />DQB1<br />DPB1<br /> | SBT | Haploid<br />(allele code<br />and allele)  | [0.9.5](https://github.com/nmdp-bioinformatics/hml/blob/0.9.5/spec/hml/0.9.5/hml_0_9_5-example4-sbtsanger.xml) |  |
| A<br />B<br />C<br /> | SBT | Haploid<br />(allele code<br /> and allele)  | [0.9.5](https://github.com/nmdp-bioinformatics/hml/blob/0.9.5/spec/hml/0.9.5/hml_0_9_5-example5-gssp.xml) |  |
| DPA1<br />DPB1 | SSO |  Haploid <br />(allele) | [0.9.5](https://github.com/nmdp-bioinformatics/hml/blob/0.9.5/spec/hml/0.9.5/hml_0_9_5-example6-sso.xml) |  |
DPA1


### Examples from previous versions of HML converted to v0.93
| Locus | Method | Interpretation<br />Format | HML | Other info | 
| ----- | ------ | --------------------- | ------- | ------- ||
| A | DNA | allele code | [0.3.0](https://github.com/nmdp-bioinformatics/dash/blob/master/hml/case.05.1a.v030.xml) | Lab 999 typed a sample for center 123 for the ABDR project for NMDP ID: 444-333-2. The typing was performed on Jan 23, 2004. The results are: <br />A*0102, A*0103 <br />A*0103, A*0106  |
| A | DNA | genotype list | [0.3.0](https://github.com/nmdp-bioinformatics/dash/blob/master/hml/case.05.1b.v030.xml)<br />[0.9.3](https://github.com/nmdp-bioinformatics/dash/blob/master/hml/case.05.1.v093.xml) | (same as above, but reported as genotype list instead of allele code)<br \>Lab 999 typed a sample for center 123 for the ABDR project for NMDP ID: 444-333-2. The typing was performed on Jan 23, 2004. The results are:<br />A*0102, A*0103 <br />A*0103, A*0106 |
| B | SBT | genotype list | [0.3.3](https://github.com/nmdp-bioinformatics/dash/blob/master/hml/ex_4_1.v033.xml)<br /> [0.9.3](https://github.com/nmdp-bioinformatics/dash/blob/master/hml/ex_4_1.v093.xml)| In this case there is an intronic or exon1 gSSP reagent that is uninformative for our local interpretation. The gssp tag with no contents is an indicator of a hemizygous product |
| B | SBT | genotype list | [0.3.3](https://github.com/nmdp-bioinformatics/dash/blob/master/hml/ex_4_2.v033.xml)<br /> [0.9.3](https://github.com/nmdp-bioinformatics/dash/blob/master/hml/ex_4_2.v093.xml)| In this case there is an intronic or exon1 gSSP reagent that is uninformative for our local interpretation. The gssp tag with no contents is an indicator of a hemizygous product |
| B | SBT | genotype list | [0.3.3](https://github.com/nmdp-bioinformatics/dash/blob/master/hml/ex_4_3.v033.xml)<br \> [0.9.3](https://github.com/nmdp-bioinformatics/dash/blob/master/hml/ex_4_3.v093.xml)| example showing GSSP as sequence instead of registered-name |
| DRB1 | SBT | genotype list | [0.3.3](https://github.com/nmdp-bioinformatics/dash/blob/master/hml/ex_5_1.v033.xml)<br /> [0.9.3](https://github.com/nmdp-bioinformatics/dash/blob/master/hml/ex_5_1.v093.xml)| There is no generic sequence in this example. It contains GSSPs that are specific for DRB1*13 and DRB1*15 |
| DRB1 | SBT | genotype list | [0.3.3](https://github.com/nmdp-bioinformatics/dash/blob/master/hml/ex_6_1.v033.xml)<br /> [0.9.3](https://github.com/nmdp-bioinformatics/dash/blob/master/hml/ex_6_1.v093.xml)| This is a homozygous sample with no generic sequence. This is up-front GSSP that is DR13 specific. |
| 2DL1<br />2DL2<br />2DL3<br />2DL4<br />2DL5<br />2DS1<br />2DS2<br />2DS3<br />2DS4<br />2DS5<br />3DL1<br />3DL2<br />3DL3<br />3DS1<br /> | SSO | genotype list | [0.3.0](https://github.com/nmdp-bioinformatics/dash/blob/master/hml/case.06.1.v030.xml)<br />[0.9.3](https://github.com/nmdp-bioinformatics/dash/blob/master/hml/case.06.1.v093.xml)| Lab 999 typed a sample for center 789 for a project entitled "KIR". The typing was performed on Sep 8, 2008. They tested fourteen KIR genes and reported presence/absence for each,along with the probe information. Each locus was reported in its own 'typing' HML element. |
| 2DL1<br />2DL2<br />2DL3<br />2DL4<br />2DL5<br />2DS1<br />2DS2<br />2DS3<br />2DS4<br />2DS5<br />3DL1<br />3DL2<br />3DL3<br />3DS1<br /> | SSO | genotype list | [0.3.0](https://github.com/nmdp-bioinformatics/dash/blob/master/hml/case.06.2.v030.xml)<br />[0.9.3](https://github.com/nmdp-bioinformatics/dash/blob/master/hml/case.06.2.v093.xml)| Same as above (6.1) except for each sample (one, in this case), all loci were reported in a single 'interpretation' element. |
