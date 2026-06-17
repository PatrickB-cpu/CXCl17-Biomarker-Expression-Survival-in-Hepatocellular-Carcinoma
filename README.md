# CXCL17 Biomarker Expression & Survival in Hepatocellular Carcinoma

[![Language: R](https://img.shields.io/badge/Language-R-276DC3.svg)](https://www.r-project.org/)
[![Analysis Type](https://img.shields.io/badge/Analysis-Survival%20Analysis-success.svg)]()
[![Methods](https://img.shields.io/badge/Methods-Cox%20Regression-orange.svg)]()
[![Project](https://img.shields.io/badge/Project-Duke%20University-blue.svg)]()

Survival analysis of **CXCL17 biomarker expression and overall survival in hepatocellular carcinoma (HCC)** using advanced time-to-event methods including Kaplan-Meier estimation, Cox proportional hazards modeling, model diagnostics, and adjusted survival curve estimation.

This repository accompanies a graduate-level biostatistics project completed as part of the **Master of Biostatistics Program at Duke University School of Medicine**.

---

# Project Overview

Hepatocellular carcinoma (HCC) is among the leading causes of cancer-related mortality worldwide. Identifying prognostic biomarkers may improve patient risk stratification, clinical decision-making, and future therapeutic development.

This project evaluates whether **CXCL17 biomarker expression** is associated with overall survival among patients diagnosed with hepatocellular carcinoma.

The analysis follows a structured clinical research workflow commonly used in academic research, pharmaceutical development, and contract research organizations (CROs).

---

# Key Results

- Evaluated CXCL17 as a potential prognostic biomarker for overall survival.
- Developed multivariable Cox proportional hazards models adjusting for clinically relevant covariates.
- Assessed proportional hazards assumptions using Schoenfeld residuals.
- Identified violations of proportional hazards assumptions and implemented stratified Cox regression.
- Generated adjusted survival curves and hazard ratio estimates.
- Produced a publication-style statistical report and formal Statistical Analysis Plan (SAP).
- Developed a fully reproducible survival analysis workflow in R and R Markdown.

---

# Research Question

## Primary Objective

Determine whether CXCL17 biomarker expression is associated with overall survival in patients diagnosed with hepatocellular carcinoma.

## Secondary Objectives

- Evaluate prognostic value of CXCL17 after adjustment for clinical covariates.
- Assess proportional hazards assumptions.
- Investigate nonlinear relationships between biomarkers and survival outcomes.
- Produce adjusted survival estimates.
- Develop a reproducible survival analysis workflow suitable for clinical research applications.

---

# Study Population

| Characteristic | Description |
|---------------|-------------|
| Disease | Hepatocellular Carcinoma (HCC) |
| Sample Size | 187 Patients |
| Outcome | Overall Survival |
| Biomarker | CXCL17 Expression |
| Analysis Type | Time-to-Event |
| Statistical Software | R |

---

# Statistical Methods

## Kaplan-Meier Survival Analysis

Nonparametric survival curves were estimated to compare survival distributions across CXCL17 expression groups.

Outputs included:

- Kaplan-Meier survival curves
- Median survival estimates
- Confidence intervals
- Number-at-risk tables

---

## Log-Rank Testing

Differences in survival distributions were evaluated using the log-rank test.

### Hypotheses

**H₀:** Survival distributions are equal

**H₁:** Survival distributions differ

---

## Cox Proportional Hazards Regression

### Unadjusted Model

```r
Surv(time, status) ~ CXCL17
```

### Adjusted Model

```r
Surv(time, status) ~ CXCL17 +
                     TumorMultiplicity +
                     AFP +
                     AST +
                     TumorSize +
                     VascularInvasion +
                     TNM
```

### Stratified Cox Model

Because proportional hazards assumptions were violated for BCLC stage, a stratified Cox model was implemented:

```r
Surv(time, status) ~ CXCL17 +
                     TumorMultiplicity +
                     AFP +
                     AST +
                     TumorSize +
                     VascularInvasion +
                     TNM +
                     strata(BCLC)
```

---

# Covariates

The following clinically relevant covariates were included in multivariable modeling:

| Variable | Clinical Relevance |
|-----------|------------------|
| Tumor Multiplicity | Disease burden |
| AFP | Tumor biomarker |
| AST | Liver function |
| Tumor Size | Disease severity |
| Vascular Invasion | Tumor aggressiveness |
| TNM Stage | Cancer stage |
| BCLC Stage | Clinical staging system |

---

# Model Diagnostics

Comprehensive diagnostic procedures were performed to evaluate model validity and assumptions.

## Proportional Hazards Assessment

- Schoenfeld residuals
- Global proportional hazards testing
- Covariate-specific proportional hazards testing

## Functional Form Assessment

- Martingale residuals
- Assessment of linearity assumptions
- Continuous covariate diagnostics

## Influence Analysis

- Deviance residuals
- DFBETAs
- Identification of influential observations

---

# Statistical Analysis Plan (SAP)

A formal Statistical Analysis Plan (SAP) was developed before analysis and included:

- Study objectives
- Endpoint definitions
- Variable specifications
- Covariate selection strategy
- Modeling procedures
- Assumption testing procedures
- Sensitivity analyses
- Reporting framework

This mirrors the planning process commonly used in clinical trials and observational research studies.

---

# Repository Structure

```text
CXCL17-Biomarker-Expression-Survival-in-Hepatocellular-Carcinoma/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── SAP/
│   └── HCC_Survival_Analysis_Plan.pdf
│
├── R/
│   ├── 01_data_cleaning.R
│   ├── 02_exploratory_analysis.R
│   ├── 03_kaplan_meier.R
│   ├── 04_cox_models.R
│   ├── 05_model_diagnostics.R
│   └── 06_adjusted_survival_curves.R
│
├── reports/
│   ├── Final_Report.pdf
│   └── Figures/
│
├── README.md
└── LICENSE
```

---

# Example Outputs

The repository includes outputs such as:

- Kaplan-Meier survival curves
- Adjusted survival curves
- Forest plots of hazard ratios
- Schoenfeld residual diagnostics
- Model diagnostic figures
- Publication-style statistical summaries

### Kaplan-Meier Survival Curve

*Insert figure here*

```markdown
![Kaplan-Meier Curve](figures/km_curve.png)
```

### Hazard Ratio Forest Plot

*Insert figure here*

```markdown
![Forest Plot](figures/forest_plot.png)
```

---

# Reproducibility

All analyses were conducted using reproducible research principles.

### Software

- R
- R Markdown
- Git
- GitHub

### Key Packages

- survival
- survminer
- tidyverse
- gtsummary
- ggplot2

The repository is organized to allow complete reproduction of all analyses from raw data through final reporting.

---

# Skills Demonstrated

## Biostatistics

- Survival Analysis
- Kaplan-Meier Estimation
- Log-Rank Testing
- Cox Proportional Hazards Modeling
- Stratified Cox Regression
- Hazard Ratio Interpretation
- Model Diagnostics
- Clinical Research Methods

## Programming

- R
- R Markdown
- Data Visualization
- Reproducible Research
- Statistical Reporting
- Version Control with Git/GitHub

## Clinical Research

- Biomarker Evaluation
- Oncology Research
- Prognostic Modeling
- Statistical Analysis Plan Development
- Clinical Data Analysis
- Publication-Style Reporting

---

# Academic Context

**BIOSTAT 713 – Survival Analysis**

Duke University School of Medicine

Master of Biostatistics Program

This project was completed as an end-to-end survival analysis exercise involving study planning, statistical modeling, assumption assessment, clinical interpretation, and reproducible reporting.

---

# Author

## Patrick Bautista

Master of Biostatistics  
Duke University School of Medicine

### Technical Skills Demonstrated

- Survival Analysis
- Cox Regression
- Kaplan-Meier Estimation
- Clinical Research
- Statistical Analysis Plans (SAPs)
- Oncology Analytics
- R Programming
- Reproducible Research

---

# Why This Project Matters

Survival analysis is a foundational methodology in clinical research, pharmaceutical development, epidemiology, and real-world evidence studies.

This project demonstrates an end-to-end clinical survival analysis workflow by combining:

- Rigorous statistical methodology
- Clinical interpretation
- Reproducible analytical practices
- Formal statistical planning
- Publication-quality reporting

The methods demonstrated in this repository closely mirror analyses routinely performed by biostatisticians working in pharmaceutical companies, biotechnology firms, contract research organizations (CROs), academic medical centers, and public health research institutions.
