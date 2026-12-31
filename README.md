# The Impact of Ban the Box Policies on Employment in the U.S.

This project looks at whether California's Ban the Box law changed employment, and whether the effect was the same for different racial and gender groups.

Ban the Box laws stop employers from asking about criminal history on job applications. The idea is to give people with a record a fairer chance at getting hired. Earlier research suggests, however, that some employers react by guessing who might have a record based on race, which could end up hurting the groups the policy was meant to help. This project tests whether that happened in California.

California's law for private employers took effect in January 2018. Texas, which had no similar law, is used as the comparison state.

## Data

The data come from the Current Population Survey (CPS) for 2016 to 2019 and cover California and Texas. The main analysis focuses on people without a college degree, since they are the group most likely to be affected by the policy.

The cleaned dataset is available [here](https://drive.google.com/file/d/1FJimrBdBHSqsUEpC2v1ai_sC_EpuqYtF/view).

## Method

The project uses a difference-in-differences design. It compares how employment changed in California after 2018 with how it changed in Texas over the same period. The model is a linear probability model estimated with weighted least squares using the CPS survey weights, with state and quarter fixed effects and standard errors clustered by state.

Because the outcome is whether a person is employed or not, each coefficient can be read as a change in the probability of being employed, in percentage points.

## Results

| Group | Coefficient | Effect | Std. error | Observations |
| :--- | :---: | :---: | :---: | :---: |
| Full population | 0.012 | +1.2 pp | 0.000 | 346,990 |
| Non-college | 0.001 | +0.1 pp | 0.000 | 128,520 |
| Black, non-college | −0.087 | −8.7 pp | 0.019 | 8,683 |
| White, non-college | 0.013 | +1.3 pp | 0.000 | 107,447 |
| Other races, non-college | −0.029 | −2.9 pp | 0.006 | 12,390 |

![Employment trends, California vs Texas](employment_trends.png)

Across the whole population, the policy is linked to a 1.2 percentage point rise in employment. For people without a college degree, the effect is close to zero.

The results look quite different by race. Among non-college workers, employment fell by 8.7 percentage points for Black workers and by 2.9 percentage points for workers of other races, while it rose by 1.3 percentage points for White workers. This fits the idea of statistical discrimination. When employers can no longer ask about criminal records directly, some may use race as a rough signal instead.

![Effects by race](effects_by_race.png)

The original analysis also estimated effects by gender, with +11.4 percentage points for men and −12.7 for women. Looking back at the regression output, both estimates come from the same model and have standard errors of zero, which suggests the two terms could not be separated properly. I have left them out of the table above until they can be re-estimated on separate samples.

## Limitations

There are only two states in the analysis. Clustering standard errors with two clusters tends to understate uncertainty, so the significance levels should be read with caution. Adding more control states or using a wild bootstrap would make the inference more reliable.

The design assumes that employment in California and Texas would have moved in the same way without the policy. A test of the quarters before 2018 shows significant differences in some of them, so this assumption may not fully hold.

The CPS does not record criminal history, so the results describe effects on demographic groups rather than on people who actually have a record.

The period after the policy is only two years long, and other changes in California around 2018 could also affect the results.

---

Course project for Econometrics II at Aalto University.
