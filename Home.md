Welcome to the tmb wiki!

### Introduction

### List of Experiments
## TCGA analysis
- [ ] List of experiments
    - [ ] TCGA WES in silico analysis
        - [ ] Targeted panels exonic, somatic, nonsynonymous vs. TCGA WES exonic, somatic, nonsynonymous
        - [ ] Targeted panels exonic, somatic, nonpathogenic vs. TCGA WES exonic, somatic, nonsynonymous
    - [ ] Targeted panels comparison
    - [ ] Determine if outliers tend to be the same patients across panels and highlight in plots

## CPD in vitro analysis (Solidv2 cases, Tempus melanoma cases run on Solidv2)
    - [ ] Main script: exonic, VAF > 5%, read depth > 200 counts
        - [ ] Algorithm variations
            - [ ] FATHMM + mutation somatic status vs mutation somatic status only             
            - [ ] Use NOMAD instead of EXAC
            - [ ] Multivariate filter (Variant database population minor allele frequency >0.1% and VAF between 35-60% to call germline, >1% germline automatically vs just population minor allele frequency > 0.1%)
            - [ ] Include intronic and intergenic regions already present in .bed file
            - [ ] Use off-target regions not in .bed file (will require .bam file level analysis)
    - [ ] Platform comparisons using same sample samples
        - [ ] Tempus (WES, hybrid-capture)
                - [ ] Solidv2 vs. Tempus WES TMB calculated by Tempus bioinformatics pipeline (Tempus WES TMB-T)
                - [ ] Solidv2 vs. Tempus WES TMB calculated by CPD bioinformatics pipeline (Tempus WES TMB-CPD)
                - [ ] Tempus WES TMB-T vs. Tempus WES TMB-CPD
                - [ ] Solidv2 vs. Tempus WES clipped to our .bed file 
        - [ ] BMS Foundation samples (targeted, hybrid-capture)  - TBD
        - [ ] UW samples (targeted, amplicon) - TBD