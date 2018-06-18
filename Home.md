Welcome to the tmb wiki!

TCGA analysis to do
- [ ] Determine if outliers tend to be the same patients across panels
- [ ] Create plots that highlight the patients that are the same across panels
- [ ] Try panels against each other instead of just WES
-


TCGA document to do
- [ ] Introduction
- [ ] List of experiments
    - [ ] TCGA WES in silico analysis
        - [ ] Targeted panels exonic, somatic, nonsynonymous vs. TCGA WES exonic, somatic, nonsynonymous
        - [ ] Targeted panels exonic, somatic, nonpathogenic vs. TCGA WES exonic, somatic, nonsynonymous
    - [ ] Targeted panels comparison
    - [ ] CPD in vitro analysis (FFPEv2 cases, Tempus melanoma cases run on FFPEv2)
        - [ ] Main script: exonic, VAF > 5%, read depth > 200 counts
            - [ ] Variations
                - [ ] FATHMM + mutation somatic status vs mutation somatic status only             
                - [ ] Use NOMAD instead of EXAC
                - [ ] Multivariate filter (Variant database population minor allele frequency >0.1% and VAF between 35-60% to call germline, >1% germline automatically vs just population minor allele frequency > 0.1%)
                - [ ] Include intronic and intergenic regions already present in .bed file
                - [ ] Use off-target regions not in .bed file (will require .bam file level analysis)