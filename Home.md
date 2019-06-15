Welcome to the tmb wiki!

## List of Experiments

### CPD in vitro analysis (Solidv2 cases, Genocity orthogonal, Tempus orthogonal)
- [ ] **Genocity platform comparison (WES, hybrid-capture)**
    - [x] Send 60 representative samples to Genocity 
        - [x] Balance for sample type (FNA, PET), tumor content, tumor type (_Jason Rosenbaum, Robyn Sussman, Priya Velu_)             
        - [x] Ensure enough sample remaining, coordinate with legal (_Robyn Sussman_)
        - [x] Retrieve, organize, and send (_Amanda Oran, Carmela Paolillo_)
    - [x] Preliminary analysis of data and algorithm adjustment (_Priya Velu_)
        - [x] Initial comparison of Genocity WES iTMB/cTMB to TMB calculated on Solidv2 data
        - [x] Adjust algorithm to use gnomAD instead of dbSNP and ExAC for germline variant removal
        - [x] Adjust algorithm to use CPD knowledge database to exclude artifacts and benign variants
        - [x] Adjust algorithm to account for degradation (<20%) and duplication (<90%)
        - [x] Compare Genocity WES iTMB to TMB calculated using updated algorithm on Solidv2 data 
    - [ ] Reprocessing of .fastq files on CPD WES pipeline 
        - [x] Run through CPD WES pipeline and generate stats (_Chase Rushton and Ashkan Bigdeli_)
        - [x] Exploratory analysis (_Derek Oldridge_)
        - [x] Calculate WES TMB using CPD TMB algorithm (_Chase Rushton and Priya Velu_)  
        - [ ] Slice WES data to Solidv2 bed, calculate TMB, and compare to Solidv2 TMB
- [ ] **Tempus platform comparison (WES, hybrid-capture)**
    - [ ] Procure sample list
       - [x] Tempus case lists for lung and colon (_Derek Oldridge and Andrew Rech_)
       - [x] Find overlapping samples with CPD (_Priya Velu_)
       - [x] Run overlapping Solidv1 samples on Solidv2 (_Amanda Oran, Carmela Paolillo_)
       - [x] Request Tempus blocks on CPD samples with different block for SolidV2 run (_Priya Velu_) 
    - [ ] Preliminary analysis of data using same algorithm in Genocity analysis 
       - [ ] Compare Tempus WES TMB to TMB calculated on Solidv2 TMB
       - [ ] Explore discrepancies 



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
- [x] **Targeted panels comparison**
    - [x] FOUNDATION vs MSKCC-IMPACT
    - [x] FOUNDATION vs UPENN
    - [x] MSKCC-IMPACT vs UPENN
        *Note: Very high concordance*
    - [x] Create summary plots
- [x] **Examine outliers**
    - [x] Same patients across panels? 
    - [x] Highlight in scatter and Bland-Altman plots
- [x] **Look at population distributions for tumor types**
    - [x] Scatter plots, histograms, density plots
- [x] **Explore error due to various variables (Derek Oldridge)**
    - [x] Poisson/Binomial subsampling estimate of error vs empirical error
    - [x] R code for 95% confidence intervals for TMB values on targeted panels
    - [ ] Account for overdispersion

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

## List of Work-Flow Items
- [ ] **Regulatory**
    - [ ] Validation document
    - [ ] Standard Operating Procedure (SOP)
    - [ ] Create training checklist and educate clinical staff
       - [ ] Test availability
       - [ ] Specimen requirements
       - [ ] Result interpretation
- [ ] **Assay Launch**
    - [ ] Report template 
    - [ ] Update lab test directories and lab website
    - [ ] Letter to Clinicians
