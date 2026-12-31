# The Impact of "Ban the Box" Policies on Employment Across Demographic Groups in the U.S.

## Overview
This project estimates how **"Ban the Box" (BTB)** legislation, specifically the **2018 California Fair Chance Act**, affected employment of low-skilled workers.

Using a **difference-in-differences (DiD)** design, it compares employment in California (treatment) with Texas (control) across racial and gender groups. The question: does removing criminal-history questions from job applications lower barriers for marginalised groups, or does it lead to **statistical discrimination**, where employers guess at criminal records from race or gender instead?

## Key findings
Effects on the probability of being employed (linear probability model, so coefficients are in **percentage points**):

| Group | Coefficient (β) | Effect | Std. error |
| :--- | :---: | :---: | :---: |
| Full population | 0.012 | +1.2 pp | 0.000 |
| Non-college (main sample) | 0.001 | +0.1 pp | 0.000 |
| Black, non-college | −0.087 | −8.7 pp | 0.019 |
| White, non-college | 0.013 | +1.3 pp | 0.000 |
| Other races, non-college | −0.029 | −2.9 pp | 0.006 |

![Employment trends, California vs Texas](employment_trends.png)

![Effects by race](effects_by_race.png)

- **Overall:** a small positive effect (+1.2 pp), which almost vanishes for workers without a degree (+0.1 pp).
- **By race:** employment fell for Black workers and rose slightly for White workers, a pattern consistent with statistical discrimination, where employers use race as a proxy for criminal records.
- **By gender:** the original analysis found +11.4 pp for men and −12.7 pp for women. On review, these come from a single model in which the male and female interaction terms overlap with the main policy term, so they are likely not separately identified. I treat them as unreliable until re-estimated on separate samples.

## Limitations
- **Only two states.** Standard errors are clustered by state, and with two clusters they understate uncertainty, so the p-values should be read with caution. A next step is wild-bootstrap inference or adding more control states.
- **Parallel trends.** The design assumes California and Texas would have moved together without the policy. An event-study with California-specific pre-period terms would test this directly.
- **No criminal-record data.** The CPS does not record criminal histories, so effects are measured for demographic groups, not for people with records.
- **Short window.** Only two years after the policy, and other California-specific changes in 2018 could also play a role.

## Data
- **Source:** Current Population Survey via [IPUMS CPS](https://cps.ipums.org/cps/)
- **Sample:** non-college-educated adults aged 25–54, 2016 Q1 – 2019 Q4
- **Raw data:** too large for GitHub. Download it [here](https://drive.google.com/file/d/1hLCHJKpVdDVQc4wInAudFaI0V5zszkpe/view?usp=sharing) and save it in the project folder as `data_ban_the_box.csv`.

## Files
| File | Contents |
| :--- | :--- |
| [Ban_the_Box_Impact.ipynb](Ban_the_Box_Impact.ipynb) | Data cleaning, regressions and charts |
| `results_data.zip` | All regression outputs as CSV |
| `tableau_results_subgroup_did.csv` | Results for the main sample |
| `tableau_results_racial_impact.csv` | Results by race |
| `tableau_results_gender_impact.csv` | Results by gender |
| `tableau_results_full_did.csv` | Results from the full model |

## How to reproduce
1. Clone the repository:
   `git clone https://github.com/dang-ngan/ban-the-box-employment.git`
2. Install `pandas`, `statsmodels`, `matplotlib` and `seaborn`.
3. Download the raw data (see above) into the project folder.
4. Unzip `results_data.zip` for the regression tables.
5. Run the notebook from top to bottom.

## Author
Vu Tuyet Ngan Dang
