# The Impact of "Ban the Box" Policies on Employment Across Demographic Groups in the U.S.

## Overview
This project estimates how **"Ban the Box" (BTB)** legislation, specifically the **2018 California Fair Chance Act**, affected employment of low-skilled workers.

Using a **difference-in-differences (DiD)** design, it compares employment in California (treatment) with Texas (control) across racial and gender groups. The question: does removing criminal-history questions from job applications lower barriers for marginalised groups, or does it lead to **statistical discrimination**, where employers guess at criminal records from race or gender instead?

## Key findings
![Employment trends, California vs Texas](employment_trends.png)

Effects on the probability of being employed (linear probability model, so coefficients are in **percentage points**):

| Group | Coefficient (β) | Effect | Significance |
| :--- | :---: | :---: | :---: |
| All non-college workers | 0.0013 | +0.13 pp | p < 0.01 |
| Black workers | −0.0851 | −8.51 pp | p < 0.01 |
| White workers | 0.0226 | +2.26 pp | p < 0.01 |
| Male workers | 0.1104 | +11.04 pp | p < 0.01 |
| Female workers | −0.1107 | −11.07 pp | p < 0.01 |

![Effects by race](effects_by_race.png)

- **Overall:** a very small positive effect for non-college workers as a whole.
- **By race:** employment rose for White workers and fell for Black workers, a pattern consistent with statistical discrimination.
- **By gender:** gains for men and losses of similar size for women, which may point to job substitution within low-skilled sectors.

## Method
Weighted least squares on CPS microdata (2016–2019), using survey weights:

$$Employed_{it} = \alpha + \beta(Treat_{i} \times Post_{t}) + \gamma X_{it} + \delta_{s} + \theta_{t} + \epsilon_{it}$$

- **Treat × Post:** the DiD term, i.e. the policy effect
- **X:** individual controls (age, sex, race, education)
- **δ and θ:** state and year-quarter fixed effects

## Limitations
- **One treated and one control state.** Standard errors may understate uncertainty, so the p-values should be read with caution.
- **Parallel trends.** The design assumes California and Texas employment would have moved together without the policy.
- **Correlation, not proof.** The pattern is consistent with statistical discrimination, but other California-specific changes in 2018 could also play a role.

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
