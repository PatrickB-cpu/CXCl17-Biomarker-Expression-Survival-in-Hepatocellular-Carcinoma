Survival Analysis in Hepatocellular Carcinoma

End-to-end survival analysis evaluating the association between CXCL17 biomarker expression and overall survival in patients with hepatocellular carcinoma (HCC).

This repository demonstrates a complete clinical research workflow including statistical analysis planning, Kaplan-Meier estimation, Cox proportional hazards modeling, assumption testing, model diagnostics, and clinical interpretation using R.

⸻

Project Overview

Hepatocellular carcinoma (HCC) is one of the most common causes of cancer-related mortality worldwide. Identifying biomarkers associated with patient prognosis may improve risk stratification and clinical decision-making.

This project evaluates whether CXCL17 expression is associated with overall survival while adjusting for clinically relevant prognostic factors.

Study Objective

Determine whether CXCL17 biomarker expression is associated with overall survival among patients with hepatocellular carcinoma.

Primary Outcome

* Overall Survival (OS)

Primary Exposure

* CXCL17 biomarker expression
* Evaluated as:
    * Continuous variable
    * Dichotomized variable (median split)

⸻

Key Skills Demonstrated

* Survival Analysis
* Kaplan-Meier Estimation
* Log-Rank Testing
* Cox Proportional Hazards Modeling
* Clinical Research Methods
* Statistical Analysis Plan (SAP) Development
* Proportional Hazards Assumption Testing
* Schoenfeld Residual Analysis
* Clinical Data Interpretation
* Reproducible Research in R

⸻

Analysis Workflow

flowchart TD
    A[Clinical Dataset]
    B[Data Cleaning & Validation]
    C[Kaplan-Meier Analysis]
    D[Cox Proportional Hazards Modeling]
    E[Model Diagnostics]
    F[PH Assumption Testing]
    G[Adjusted Survival Estimates]
    H[Clinical Interpretation]
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H

⸻

Methods

Study Population

* Patients diagnosed with hepatocellular carcinoma
* Sample size: n = 187

Covariates

* Tumor Multiplicity
* Alpha-Fetoprotein (AFP)
* Aspartate Aminotransferase (AST)
* Tumor Size
* Vascular Invasion
* TNM Stage

Statistical Methods

Unadjusted Analysis

* Kaplan-Meier survival estimation
* Log-rank testing

Adjusted Analysis

Multivariable Cox proportional hazards regression adjusting for:

* Tumor Multiplicity
* AFP
* AST
* Tumor Size
* Vascular Invasion
* TNM Stage

Model Diagnostics

* Proportional hazards assessment
* Schoenfeld residual analysis
* Influential observation assessment
* Functional form evaluation

Special Modeling Consideration

BCLC stage demonstrated evidence of proportional hazards violation and was incorporated through stratification methods during adjusted analyses.

⸻

Results Snapshot

* 187 patients included
* CXCL17 evaluated as both continuous and dichotomized exposure
* Kaplan-Meier and Cox regression analyses completed
* Multivariable adjustment performed using clinically relevant covariates
* Proportional hazards assumptions formally assessed
* Publication-style statistical reporting produced

⸻

Repository Structure

.
├── R/
│   ├── data_prep.R
│   ├── km_analysis.R
│   ├── cox_models.R
│   └── diagnostics.R
│
├── output/
│   ├── figures/
│   └── tables/
│
├── docs/
│   ├── SAP.pdf
│   └── Final_Report.pdf
│
└── README.md

⸻

Reproducibility

Analyses were conducted using R and R Markdown.

Core packages include:

Package	Purpose
survival	Survival modeling
survminer	Survival visualization
gtsummary	Publication tables
tidyverse	Data management
gt	Reporting

install.packages(
  c(
    "survival",
    "survminer",
    "gtsummary",
    "tidyverse",
    "gt"
  )
)

⸻

Clinical Significance

This project demonstrates the application of modern survival analysis techniques to evaluate prognostic biomarkers in oncology, emphasizing both statistical rigor and clinical interpretability.

⸻

Author

Patrick Bautista

M.S. Biostatistics & Bioinformatics
Duke University School of Medicine

Advisor: Marissa Ashner, PhD

⸻

License

Released under the MIT License.
