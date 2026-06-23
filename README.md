# Student Audience Segmentation — Survey Analysis & Weighting

**Author:** Nupur Negi  
**Tools:** Python, pandas, NumPy, SciPy, matplotlib, seaborn  
**Context:** Independent portfolio project (2025)

---

## What this project does

Analyses student demographic, lifestyle and academic performance data to identify distinct student segments and their brand receptivity — the kind of insight a student marketing platform would use to pitch advertisers.

## The question it answers

> How do engagement, lifestyle and digital access vary across student demographics, and which student segments represent the most addressable audience for brand partners?

## Key findings

- **Post-stratification weighting materially shifts gender and location distributions** — raw survey proportions over-represent urban students; weighted results are meaningfully different and more actionable for national campaign planning.
- **Internet access gap is significant by location (p < 0.05):** rural students show lower internet access rates, meaning digital-only campaigns systematically under-reach this audience.
- **Four distinct student segments identified:** Engaged & Social, Academic Focused, Socially Driven, and Disengaged — each with a distinct brand receptivity and channel preference profile.
- **Parental education predicts social activity:** students from lower parental education backgrounds show higher social engagement, representing an under-served segment for employment, financial services and skills platforms.

## Methodology

1. **Client brief** — framed as a real commercial question before touching data
2. **Data audit** — shape, missing values, implausible records, withdrawal flags
3. **Cleaning** — recode, label, create derived variables (age band, parental education score)
4. **Post-stratification weighting** — ratio weights by gender and location against Portuguese national benchmarks; normalised to preserve effective N
5. **Crosstabulation** — three weighted crosstabs with chi-square significance testing
6. **Segment construction** — composite engagement score from grade, study time, absences; four segments via threshold rules
7. **Brand recommendations** — three actionable findings for a student marketing platform

## Repository structure

```
student-audience-survey-analysis/
├── notebooks/
│   └── student_survey_analysis.ipynb   # Full analysis with outputs
├── data/
│   └── student-mat.csv                 # UCI Student Performance dataset
├── outputs/
│   ├── 01_weighting_impact.png
│   ├── 02_studytime_by_gender.png
│   ├── 03_internet_by_location.png
│   ├── 04_goout_by_parental_edu.png
│   └── 05_segment_profiles.png
└── README.md
```

## How to reproduce

1. Clone this repository
2. Install dependencies: `pip install pandas numpy scipy matplotlib seaborn jupyter`
3. Run `notebooks/student_survey_analysis.ipynb`

## Dataset

UCI Student Performance Dataset — 395 secondary school students, 33 variables.  
Source: https://archive.ics.uci.edu/dataset/320/student+performance

Cortez, P. and Silva, A. (2008). Using Data Mining to Predict Secondary School Student Performance. EUROSIS.
