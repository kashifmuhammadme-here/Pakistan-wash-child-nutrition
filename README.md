# Household WASH Conditions and Child Nutrition in Pakistan

**An observational Python analysis of the Pakistan Demographic and Health Survey (PDHS) 2017–18**  
**Author:** Kashif Muhammad · **Status:** Independent graduate-admissions research portfolio project

## Research question

What is the relationship between household access to improved drinking-water sources and improved non-shared sanitation and nutritional status among children under five in Pakistan?

This is an **observational association study**, **not** an impact evaluation. The aim is to demonstrate survey-data preparation, transparent coding, regression modeling, and careful interpretation of confounding.

## Contents

- `Pakistan_WASH_Child_Nutrition_PDHS2017_18_REVISED.ipynb` — reproducible Google Colab / Python notebook.
- `Project1_WASH_Child_Nutrition_Revised_Paper.pdf` — concise working paper with tables, figures, methods, and limitations.
- `Project1_WASH_Child_Nutrition_Revised_Paper.docx` — editable Word version of the paper.

## Data access (important)

The original PDHS data files are **not public-domain project assets** and **are not included in this repository**. To reproduce the study, request the appropriate data access from [The DHS Program](https://dhsprogram.com/data/available-datasets.cfm) and download:

- `PKKR71FL.DTA` — 2017–18 Pakistan Children's Recode
- `PKHR71FL.DTA` — 2017–18 Pakistan Household Recode

Keep both files in a **private** folder. **Do not upload or commit DHS `.DTA` files** to a public repository. Data access is subject to DHS permission and conditions of use.

## How to reproduce in Google Colab

1. Request and obtain authorized copies of the two `.DTA` files.
2. Store them together in a private Google Drive folder.
3. Open the `.ipynb` notebook in Google Colab.
4. In Section 1, update `folder_candidates` to point to your private data folder, or set `PDHS_DATA_DIR` to its absolute path in the Colab runtime. The notebook also checks the author's original folder name, including a version with a trailing space.
5. In Colab, select **Runtime → Run all**, and authorize Google Drive when prompted.
6. Confirm the checks and tables: the final analytical sample should be **3,321 children**. The analysis should reproduce all aggregate figures and regression coefficients reported in the paper.

Python libraries used: `pandas`, `numpy`, `matplotlib`, and `statsmodels`. Colab also provides `google.colab` for Drive access.

## Analysis overview

- **Primary outcome:** height-for-age z-score (HAZ), from `hw70`.
- **Secondary outcome:** stunting (HAZ < −2), binary.
- **WASH variables:** improved drinking-water source (`v113`, with `hv202` for bottled-water classification), and improved non-shared sanitation (`v116` and `v160`).
- **Controls:** wealth quintile, maternal education and age, child age and sex, residence, and region.
- **Sample:** 3,321 children with usable HAZ/WASH classifications and positive standard national weight (`v005`).
- **Methods:** survey-weighted descriptive statistics, three progressively adjusted unweighted OLS models, one weighted OLS with primary-sampling-unit-clustered standard errors, and secondary exploratory **unweighted** logistic models for stunting.

## Selected findings

- Weighted stunting prevalence: **56.0%** for unimproved drinking-water sources versus **35.9%** for improved sources (unadjusted descriptive comparison).
- Weighted mean HAZ: **−1.97** for unimproved/shared sanitation versus **−1.33** for improved non-shared sanitation (unadjusted descriptive comparison).
- Main weighted full-control HAZ model: improved water coefficient **0.218** (p = 0.114), sanitation coefficient **0.158** (p = 0.060). Neither is significant at 5%.
- Exploratory adjusted unweighted logistic model: drinking-water odds ratio **0.754** (p = 0.038). This means lower **odds**, not a 25 percentage-point decrease in the probability of stunting.

## What the results do **not** show

Cross-sectional associations are not causal impacts. WASH classifications do not directly test water quality. The DHS wealth index partly incorporates drinking-water and sanitation characteristics, so coefficient attenuation after adding wealth is **not proof** that wealth independently explains the gap. The weighted HAZ model clusters standard errors at the PSU but does not explicitly incorporate survey strata, and the logistic models do not use survey-design-adjusted standard errors. Results refer to the defined analytical sample, not automatically to all children in Pakistan.

## Data citation

National Institute of Population Studies (NIPS) [Pakistan] & ICF. (2019). *Pakistan Demographic and Health Survey 2017–18*. NIPS and ICF. See the official [PDHS report](https://nips.org.pk/images/1637035253a625fbd5-8a26-458e-ace6-5877a3d7344d.pdf).
