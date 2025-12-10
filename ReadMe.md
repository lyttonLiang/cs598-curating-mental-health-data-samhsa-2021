# Curating Mental Health Data for Public Insight  
### A Case Study Using SAMHSA Mental Health Client-Level Data (MH-CLD), 2021  
**Author:** Lytton Liang  
**Course:** CS598 – Foundations of Data Curation  
**Project Year:** 2025  

---

# Project Overview

This project demonstrates a complete data curation lifecycle using the **USGS Science Data Lifecycle Model (SDLM)** applied to the **2021 SAMHSA Mental Health Client-Level Data (MH-CLD)**.  
The dataset contains millions of anonymized mental health service records from state agencies across the United States.

The project objectives are to:
- Curate the raw coded dataset into an interpretable, human-readable format  
- Analyze demographic and diagnostic patterns for public insight  
- Preserve all curated artifacts and workflows for long-term reuse  
- Publish findings, documentation, and citation metadata  

---

# Project Files

- `mhcld_puf_2021.csv` — raw dataset  
- `mhcld2021_curated.csv` — curated dataset  
- `client.csv`, `diagnosis.csv`, `geography.csv` — normalized tables  
- `variable_reduction_log.csv`  
- `codebook.pdf`
- `data dictory.txt`
- Progress notebook (HTML)  
- Final notebook (HTML)  
- Progress report.PDF  
- Final report.PDF
- `ReadMe.md`  

---
## Data Access

Due to file size constraints and repository best practices, the full curated dataset is not stored directly in this GitHub repository.The main curated file used in the analysis is:

- `mhcld2021_curated.csv` – cleaned and standardized version of the 2021 SAMHSA MH-CLD dataset

This file can be downloaded from the following location:

- **Curated dataset download (Box):** [mhcld2021_curated.csv](https://uofi.box.com/s/8pdne2159oolwpqyk034709ymsna1n2w)

After downloading, place the file in the project root (or the `data/` directory, if used) so that the Jupyter Notebook can load it correctly.


# USGS Science Data Lifecycle Model

1. **Plan** – Define project goals, scope, and feasibility  
2. **Acquire** – Obtain MH-CLD dataset, codebook, and metadata  
3. **Process** – Clean, standardize, transform, and document all data operations  
4. **Analyze** – Generate visualizations and extract insights  
5. **Preserve** – Store curated datasets, documentation, and reproducible workflows  
6. **Publish** – Compile final report, metadata, and deliverables  

---

# Source Dataset

- **Dataset:** SAMHSA Mental Health Client-Level Data (MH-CLD), 2021 Public Use File  
- **Provider:** Substance Abuse and Mental Health Services Administration (SAMHSA)  
- **Access:**  https://www.samhsa.gov/data/data-we-collect/mh-cld-mental-health-client-level-data/datafiles/2021
- Contains demographic, diagnostic, and service-related behavioral health information.

---

# Data Ingestion & Initial Processing

- Loaded the raw file (`mhcld_puf_2021.csv`) using `pandas`  
- Reviewed variable structure, codebook definitions, and missingness  
- Identified essential variables for curation:
  - Age, Sex, Race, Ethnicity, Education, Living Arrangement  
  - Diagnostic flags  
  - Service and geography indicators  

---

# Data Cleaning & Standardization

Key transformations include:

- Converted coded fields into descriptive human-readable labels:
  - `AGE_LABEL`, `SEX_LABEL`, `EDUC_LABEL`, `RACE_LABEL`, `ETHNIC_LABEL`, `LIVARAG_LABEL`
- Consolidated diagnostic indicators into a unified field:
  - `MH_LABEL`
- Removed invalid, unknown, or redundant variables  
- Standardized value categories and naming conventions  
- Logged removed and retained variables in:
  - `variable_reduction_log.csv`  
- Constructed normalized tables:
  - `client.csv`, `diagnosis.csv`, `geography.csv`

---

# Curated Dataset

The final integrated curated dataset:

- **File:** `mhcld2021_curated.csv`
- Includes:
  - Clean demographic labels  
  - Consolidated diagnosis categories  
  - Service-related fields  
  - State/region mappings  
- Format: **CSV (stable, long-term preservation compatible)**  

---

# Analysis Workflow

Performed in the Jupyter notebook (HTML export included):

### Demographic Analysis
- Gender distribution  
- Age distribution  
- Education level distribution  


### Diagnosis Analysis
- Heatmap: Diagnoses × Age groups  
- Top 5 diagnoses by age  
- Gender × Diagnosis analysis  
- Education × Diagnosis analysis  

Analysis scripts and visualizations are reproducible directly from the notebooks.

---

# Key Findings

- **Depression, anxiety, and trauma-related disorders dominate** across most age groups  
- **ADHD and conduct disorders** strongly concentrated in youth  
- **Psychotic disorders increase** with age  
- **Gender differences**: females show more internalizing disorders; males show more externalizing disorders  
- **Education level correlates** with diagnostic distributions  
- Data curation significantly improves interpretability and analytical clarity  ..

---

# Preservation Notes

Preserved artifacts include:

- Curated dataset: `mhcld2021_curated.csv`  
- Intermediate normalized tables (client, diagnosis, geography)  
- HTML notebooks:
  - Progress (Processing)
  - Final (Analysis)
- Full reports (Progress + Final)
- README documentation  
- Variable reduction logs  
- Original data dictionary & codebook  

These materials ensure the project can be **reproduced, understood, and reused**.

---

# Publish Step

Publishable outputs includes:

- **Final project report** (summary of methods, findings, and observations)  
- **Curated datasets** for reuse  
- **Jupyter Notebook** for reproducibility  
- **Citation metadata**  
- **README documentation**  

---

# Reproducibility Instructions

### Requirements
- Python 3.x  
- pandas  
- numpy  
- seaborn  
- matplotlib  
- jupyter  

### To Reproduce Analysis
1. Place `mhcld2021_curated.csv` in the same folders as the notebook  
2. Open:
   - `Final-Curating Mental Health Data for Public Insight 2021.ipynb`  
3. Run all cells to regenerate analysis and visualizations  

HTML versions can be viewed without executing code.

---

# Citation Metadata

**Dataset Citation:**  
Substance Abuse and Mental Health Services Administration (SAMHSA).  
*Mental Health Client-Level Data (MH-CLD), 2021 Public Use File.*  
https://www.samhsa.gov/data/

---



```python

```
