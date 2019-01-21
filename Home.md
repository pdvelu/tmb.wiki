Welcome to the tmb wiki!

## List of Experiments
### TCGA analysis
**TCGA cancer types:** LUAD, LUSC, SKCM, COAD, LGG, GBM\
**Coverage files available:** Foundation - gene list only, MSKCC and UPENN - gene lists and .bed files\
*Note: Many cases (in LGG up to 100 though most around 30-50) are eliminated when plotting against WES since TMB = 0.
- [x] **Pre-process data**
    - [x] TCGA WES data - filter for exonic, somatic, nonsynonymous mutations only
    - [x] TCGA WES data - filter for exonic, somatic, pathogenic mutations only
    - [x] Cut both TCGA WES filtered data files to .bed files (MSKCC and UPENN)
    - [x] Cut both TCGA WES filtered data files to gene lists (FoundationOne, MSKCC, UPENN)
- [x] **TCGA WES in silico analysis**
    - [x] Targeted panels exonic, somatic, nonsynonymous vs. TCGA WES exonic, somatic, nonsynonymous\
            *Note: The WES estimate can be higher, the same, or lower than the targeted panel depending on tumor type; lower concordance of high outliers between panels with some tumor types*
    - [x] Targeted panels exonic, somatic, nonpathogenic vs. TCGA WES exonic, somatic, nonsynonymous
    - [x] Create summary plots
        - [x] Scatter plots with linear regression line of best fit, save model stats as .txt 
        - [x] Bland-Altman plot
- [x] **Targeted panels comparison**
    - [x] FOUNDATION vs MSKCC-IMPACT
    - [x] FOUNDATION vs UPENN
    - [x] MSKCC-IMPACT vs UPENN
        *Note: Very high concordance*
    - [x] Create summary plots
        - [x] Scatter plots with linear regression line of best fit, save model stats as .txt 
        - [x] Bland-Altman plot
- [x] **Examine outliers**
    - [x] Same patients across panels? 
    - [x] Highlight in scatter and Bland-Altman plots
- [x] **Look at population distributions for tumor types**
    - [x] Scatter plots, histograms, density plots
- [x] **Explore error due to various variables (Derek Oldridge)**
    - [x] Poisson/Binomial subsampling estimate of error vs empirical error
    - [x] R code for 95% confidence intervals for TMB values on targeted panels
    - [ ] Account for overdispersion


### CPD in vitro analysis (Solidv2 cases, Tempus melanoma cases run on Solidv2)
- [ ] **Main script: VAF > 5%, read depth > 200 counts if 4% < VAF < 5%**
    - [ ] Algorithm variations on germline variant removal
        - [x] FATHMM + mutation somatic status vs mutation somatic status only             
        - [ ] Use gnomAD instead of EXAC and dbSNP
        - [x] Multivariate filter (Variant database population minor allele frequency >0.1% and VAF between 35-60% to call germline, >1% germline automatically vs just population minor allele frequency > 0.1%)
    - [ ] Algorithm variations on genomic regions interrogated    
        - [x] Include intronic and intergenic regions already present in .bed file
        - [ ] Use off-target regions not in .bed file (will require .bam file level analysis)
- [ ] **Tempus platform comparison using same samples (WES, hybrid-capture)**
    - [x] Obtain WES from Nathanson lab and discuss with Brad about their pipeline (Ashkan Bigdeli)
    - [x] Process WES data through our pipeline for Solid V2 (Ashkan Bigdeli)
    - [ ] Solidv2 vs. Tempus WES TMB calculated by Tempus bioinformatics pipeline (Tempus WES TMB-T) 
    - [ ] Solidv2 vs. Tempus WES TMB calculated by CPD bioinformatics pipeline (Tempus WES TMB-CPD) 
    - [ ] Tempus WES TMB-T vs. Tempus WES TMB-CPD 
    - [ ] Solidv2 vs. Tempus WES clipped to our .bed file 
- [ ] **Genocity platform comparison using same samples (WES, hybrid capture)**   
    - [x] Select ~60 cases run on Solid Tumor V2 for WES (Jason Rosenbaum) 
    - [x] Find cases and determine if usable, coordinate with legal (Robyn Sussman)
    - [x] Send to Genocity (Amanda Oran and Carmela Paolillo)
    - [ ] Discuss WES pipeline with Genocity bioinformatics team
    - [ ] Process WES data through our pipeline for Solid V2
    - [ ] Compare Solid V2 results to TMB value from Genocity
    - [ ] Compare Solid V2 results to WES from Genocity clipped to Solid V2 .bed file
- [ ] **Validation set of n=55 samples** 
    - [ ] Number mutations on CPD report
    - [ ] TMB from approximation of Foundation method
    - [ ] TMB from gnomAD filtering, removal of synonymous variants
    - [ ] TMB from gnomAD filtering, inclusion of synonymous variants, and removal of pathogenic (COSMIC)
    - [ ] TMB from Genocity WES
- [ ] **UW samples (targeted, amplicon) - TBD**

### CPD outcomes analysis 
- [x] **Non-small cell lung cancer (NSCLC) and immunotherapy** (Paul Hess)
    - [x] Create list of patients tested on Solidv2 and placed on immunotherapy
    - [x] Record PD-L1 IHC results
    - [x] Record CD3+ IHC results (if available)
    - [x] Collect longitudinal data on response (3 months, 6 months, 9 months, 12 months)
        - [x] Therapy
        - [x] Clinical assessment
        - [x] Radiology
    - [x] Create summary plots
        - [x] PD-L1 IHC, CD3+, and TMB correlation
        - [x] ROC curves to determine optimal cut-offs
        - [x] Survival curves with TMB stratification (low, indeterminate, high)
- [ ] **Melanoma and immunotherapy**
    - [ ] Create list of patients tested on Solidv2 and placed on immunotherapy
    - [ ] Record PD-L1 IHC results (if available)
    - [ ] Record CD3+ IHC results (if available)
    - [ ] Collect longitudinal data on response (3 months, 6 months, 9 months, 12 months)
        - [ ] Therapy
        - [ ] Clinical assessment
        - [ ] Radiology
    - [ ] Create summary plots
        - [ ] PD-L1 IHC, CD3+, and TMB correlation
        - [ ] ROC curves to determine optimal cut-offs
        - [ ] Survival curves with TMB stratification (low, indeterminate, high)
- [ ] **Colorectal carcinoma and MSI status**
    - [ ] Create list of patients tested on Solidv2 with colorectal carcinoma
    - [ ] Record mismatch repair (MMR) IHC results
    - [ ] Record microsatellite instability (MSI) results
    - [ ] Create summary plots
