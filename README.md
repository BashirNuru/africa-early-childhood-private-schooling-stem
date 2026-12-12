# Who Learns Where, and What? Early Childhood Access, Private Schooling and the STEM Gender Gap in Africa

This data analytics project uses UNESCO Institute for Statistics data (225 countries, 1970–2026) to compare Africa with the rest of the world on three SDG 4 questions:
- How many young children are in pre-primary education?
- How much schooling is privately provided?
- Who graduates in STEM and ICT?

It includes a spotlight on Kenya.

**Tools:** Python · pandas · NumPy · matplotlib · seaborn · SciPy · country_converter · Jupyter

![Pre-primary enrolment by continent](images/01_preprimary_by_continent.png)

---

## Research questions
1. **Early childhood access (SDG 4.2):** what share of pre-primary-age children are enrolled in Africa, and is it rising?
2. **Private schooling:** what share of enrolment is private at each level, and where is it largest?
3. **Does private provision fill the gap?** Do countries with more private pre-primary provision have higher enrolment?
4. **STEM and ICT:** what share of graduates study STEM and ICT, and how big is the gender gap?
5. **Kenya:** how does Kenya compare with East Africa and the continent?

## Key findings

| | Africa | Rest of world |
|---|---|---|
| Pre-primary net enrolment (median country) | **25.8%** | 75.1% (world aggregate 54%) |
| Private share of primary enrolment | **17%** | 10% |
| Private share of pre-primary enrolment | **34%** | 26% |
| Tertiary graduates from STEM | **18%** | ~25% in Asia and Europe |
| STEM gender gap (male minus female share) | **9 pp** | 19 pp globally |

- **Pre-primary enrolment is lowest in Africa.** The gap is highly significant (Mann-Whitney p < 0.001). Rates range from 2% (Chad) to 84% (Seychelles).
- **Enrolment is rising but not catching up.** 27 of 36 countries improved since 2010–14, but the median gain (+7.4 pp) is the same as the rest of the world's.
- **Private provision doesn't fill the gap.** There is no link between the private share and pre-primary enrolment (Spearman ρ = −0.10, n = 187, not significant).
- **The STEM gender gap is almost universal.** Men are more likely than women to graduate in STEM in 97% of 149 countries.
- **Kenya:** pre-primary enrolment is 57.7% (2023), above the world aggregate, but the series has no data for 2010–2022. 14% of female and 25% of male graduates studied STEM.

<p float="left">
  <img src="images/03_private_share_by_level.png" width="49%" />
  <img src="images/05_private_vs_enrolment.png" width="49%" />
</p>

![STEM by sex](images/06_stem_by_sex_africa.png)

## Methodology
1. **Data understanding.** Profiled the 40-column SDMX export. 25 columns are constant metadata, which left 4 indicators.
2. **Cleaning.**
   - Dropped public/private pairs that were 0/0 (4,396) or did not sum to about 100%, and recalculated the private share from the remaining pairs.
   - Treated placeholder zeros in enrolment rates and graduate shares as missing.
   - Mapped countries to continent and UN sub-region.
   - Used each country's latest value from 2015 onwards.
3. **Exploratory analysis.** Distributions by continent, rankings within Africa, a heatmap of private share by level, and a dumbbell chart of the STEM gender gap.
4. **Statistical tests.**
   - Mann-Whitney U: Africa vs the rest of the world.
   - Wilcoxon signed-rank: change over time, and female vs male STEM share.
   - Spearman correlation: private share vs enrolment.
   - Gender parity index for pre-primary enrolment.

## Repository structure
```
├── UNESCO_UIS_Africa_Analysis.ipynb   # full analysis (executed)
├── data/
│   └── uis_tidy.csv.gz                # cleaned long-format extract (12 columns)
├── outputs/                           # latest-value tables produced by the notebook
├── images/                            # charts used in this README
└── requirements.txt
```

## How to run
```bash
pip install -r requirements.txt
jupyter notebook UNESCO_UIS_Africa_Analysis.ipynb
```
The notebook runs from `data/uis_tidy.csv.gz`. To rebuild it from the raw export, place `UNESCO_UIS.csv` (about 100 MB, too large for GitHub) in `data/`.

## Data source
UNESCO Institute for Statistics (UIS) education statistics, as distributed in the World Bank Data360 dataflow `WB.GGH.EDU:DF_UNESCO_UIS (1.0.0)`. The underlying sources are country submissions to the UIS survey and the UNESCO-OECD-Eurostat (UOE) data collection. Population data come from UN-DESA WPP 2024.

## Limitations
- Each country's latest year differs (2015–2026), and 13 African countries have no recent pre-primary data.
- Countries define "private" differently, and some count government-aided schools as private.
- Graduate shares describe the mix of subjects studied, not the number of graduates.
- Kenya's pre-primary series has a 13-year gap, so the 2009–2023 change should be checked against national data.

---
**Author:** Bashir Omondi Nuru · Educator, Fellow of the Royal Geographical Society, data science trainee (Moringa School)
Companion project: [Public Education Spending in Africa](https://github.com/BashirNuru/africa-education-spending-analysis)
