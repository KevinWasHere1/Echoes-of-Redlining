# Echoes of Redlining

**Do San Diego neighborhoods that were redlined in the 1930s still carry a heavier pollution burden today?**

This project combines 1930s Home Owners' Loan Corporation (HOLC) redlining maps with California's modern CalEnviroScreen environmental data to test whether historical housing discrimination still shows up in present-day environmental health disparities across San Diego County ZIP codes.

---

## Key Findings

![HOLC grade vs pollution burden](Images/grade_vs_pollution.png)

- **Worse historical grades track with higher pollution today.** Across the 15 ZIP codes with both a historical HOLC grade and modern pollution data, grade correlates with CalEnviroScreen Pollution Burden Score at **r ≈ 0.62 (p ≈ 0.01)**.
- **The pattern is broad, not driven by a single pollutant.** Impaired waters, solid waste, groundwater threats, toxic releases and diesel particulate matter all rise as HOLC grades get worse.
- **Redlined (C/D) ZIP codes average a higher pollution burden** than higher-graded (A/B) ZIP codes: 5.58 vs 4.79. With only 15 ZIP codes, the group difference is suggestive but not statistically significant (Welch's t-test, p = 0.085).
- **Redlining and present-day poverty are tightly entangled.** In a regression that includes both, multicollinearity in the small sample keeps either one from being significant on its own (R² = 0.42). Historical grade and modern poverty correlate at r ≈ 0.67.
- **San Diego as a whole is less burdened than counties like Los Angeles and Fresno**, but inequality *within* the county still follows historical redlining lines.

![Redlined vs higher-grade ZIP codes](Images/redlined_vs_higher_grade.png)

## Data

| Dataset | Source | Used for |
|---|---|---|
| CalEnviroScreen 5.0 (draft) | [CA Office of Environmental Health Hazard Assessment](https://data.ca.gov/dataset/draft-calenviroscreen-5-0) | Pollution and socioeconomic indicators for ~9,100 census tracts |
| Mapping Inequality | [University of Richmond](https://dsl.richmond.edu/panorama/redlining/) | 1930s HOLC neighborhood grades (A–D), mapped to modern ZIP codes |
| SD County ZIP Codes & HHSA Regions | [San Diego County](https://www.sandiegocounty.gov/) | Linking ZIP codes to county regions |

## Methods

- **Cleaning and aggregation:** Filtered to San Diego County, removed zero-population tracts, imputed missing values with medians, and collapsed census tracts to ZIP codes using **population-weighted means**.
- **Redlining score:** Neighborhoods were graded A–D, and many ZIP codes span several grades, so each ZIP code got an **area-weighted average HOLC grade** (A = 1 → D = 4).
- **Analysis:** Pearson correlation, Welch's two-sample t-test, OLS regression controlling for poverty (`statsmodels`), and feature comparison using adjusted R².

**Tools:** Python, pandas, NumPy, SciPy, statsmodels, matplotlib, seaborn, Jupyter

## Limitations

- **Small sample.** Only 15 ZIP codes overlap with historical HOLC maps, which limits statistical power.
- **ZIP-level grades are approximations.** HOLC neighborhoods don't line up with modern ZIP boundaries.
- **Correlation, not causation.** Poverty and other factors are deeply intertwined with redlining history.

## Running the Notebook

```bash
pip install pandas numpy scipy statsmodels matplotlib seaborn requests tqdm
jupyter notebook 03-FinalProject.ipynb
```

The notebook downloads the raw data automatically into `data/00-raw/`.

## My Role

- **Found and evaluated the data:** identified CalEnviroScreen, the University of Richmond's Mapping Inequality project, and San Diego County's ZIP code/region data as sources that could be joined to answer the question
- **Framed the project:** developed the research question and hypothesis
- **Cleaned all three datasets:** handled missing values and zero-population tracts, collapsed census tracts to ZIP codes using population-weighted means, and turned overlapping HOLC neighborhoods into an area-weighted grade per ZIP code
- **Visualization:** built the Estimated HOLC Grades by ZIP Code charts

## Team

Built as the final project for **COGS 108: Data Science in Practice** at UC San Diego.

- **Kevin Sears**: background research, data curation, conceptualization, writing
- **Adrian Toma**: analysis, visualization, methodology, data curation
- **Nuraiym Mirbekova**: analysis, methodology, visualization
- **Grace Beatty**: analysis, data curation, visualization

Earlier project stages (proposal, data checkpoint, EDA) are in the [`process/`](process/) folder.
