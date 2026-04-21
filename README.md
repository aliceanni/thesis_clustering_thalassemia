# Thalassemic Patient Clustering Analysis

---

## Overview

This project applies **unsupervised machine learning** to identify clinically meaningful subgroups among splenectomized thalassemic patients registered in the Italian Network of Asplenia (INA) database.

The analysis explores how patients differ in their post-splenectomy management — including vaccination profiles, therapeutic strategies, and clinical outcomes — using K-Means clustering validated by multiple internal metrics. A genotype classification module further characterises the identified clusters by beta-globin mutation profiles.

---

## Research Context

This study was carried out in the context of the research project:

> **ABCare: The Asplenia Biobanking Community: from Analytes to theRapEutic decision making**  
> Supported by the **2022 PRIN ministerial program** (project code: `2022Y59MHL_LS7_PRIN2022`)

The data used in this study were obtained from the dataset collected by the **Italian Network of Asplenia (INA)**, established in Italy in 2014, coordinated by:
- The **Pediatric Hematology and Oncology Center** of the University of Campania "Luigi Vanvitelli" in Naples
- The **Italian Society of Thalassaemia and Haemoglobinopathies (SITE)**

> **Data Privacy Notice:** Raw patient data cannot be shared due to clinical privacy regulations (sensitive health data). The notebook is shared for methodological transparency only.

---

## Methods

### Pipeline Overview

```
Raw clinical data
       │
       ▼
1. Patient Selection (splenectomized thalassemic patients)
       │
       ▼
2. Preprocessing
   ├── Binary variable encoding (0/1 → YES/NO)
   ├── Null value handling (columns with >85% missing values dropped)
   └── Label Encoding for categorical variables
       │
       ▼
3. Feature Selection
   └── Variance Threshold (threshold = 0.05)
       │
       ▼
4. Normalization
   └── Vaccination/follow-up variables normalized by follow-up duration
       │
       ▼
5. K-Means Clustering (k = 2)
   ├── k selected via Elbow Method and confirmed by internal metrics
   └── Silhouette Score, Calinski-Harabasz Score, Davies-Bouldin Score
       │
       ▼
6. Visualization
   └── t-SNE and PCA plots
   ├── Key variables plots
   └── Statistical tests (Fisher's exact test, Mann-Whitney U)
       │
       ▼
7. Retrieve columns
       │
       ▼
8. Key variables plots
   ├── Basic pathology area plots
   ├── Age group at splenectomy plots
   ├── Vaccination plots
   ├── Clinical events and Therapies plots
   └── Statistical tests (Fisher's exact test, Mann-Whitney U)
       │
       ▼
9. Beta-Genotype Classification
   ├── Mutation mapping (β⁰, β⁺, β⁺⁺) to functional severity categories
   ├── Compound genotype derivation (homozygous / compound heterozygous)
   └── Genotype distribution analysis (Chi-square test)
```

### Clustering Validation Scores

| Metric | Score | Interpretation |
|---|---|---|
| Silhouette Score | 0.543 | Moderate to good cluster separation |
| Calinski-Harabasz | 919.7 | High inter-cluster density ratio |
| Davies-Bouldin | 0.667 | Low intra-cluster scatter (lower is better) |

---

## Key Findings

### Patient Clusters

Two clinically distinct patient clusters were identified:

| Feature | Cluster 0 (n=390) | Cluster 1 (n=170) |
|---|---|---|
| Age group | Predominantly pediatric (69.7%) | Exclusively adult (100%) |
| Thalassemia type | Mostly TDT (76.9%) | Mostly NTDT (52.4%) |
| Transfusion therapy | High (84.1%) | Lower (57.6%) |
| Vaccination compliance (pneumo) | Lower (14.4% prophylaxis) | Higher (41.2% prophylaxis) |
| Thrombotic events | 12.3% | 22.9% |

### Beta-Globin Genotype Analysis

Beta-globin mutation alleles were mapped to functional severity categories.

---


## Author

**Alice Annicchiarico**  
M.Sc. Bioinformatics — University of Rome Tor Vergata  
Internship: ICAR-CNR, Naples  

---

## Acknowledgements

This work was developed during an internship at **ICAR-CNR (Naples)** as part of the Master's thesis in Bioinformatics at the **University of Rome Tor Vergata**.

Special thanks to the INA network coordinators and the research team of the ABCare project for data access and clinical guidance.
