# Is It the Drink? 🍺

**Does more drinking mean more crime?**
ACDT Project #1 · Group 17 · Hanyang University

🔗 **Live scrollytelling page:** https://zung37-alt.github.io/is-it-the-drink/
💻 **Code repository:** https://github.com/zung37-alt/ACDT_G17_code_repository_hub

## About
We tested a common belief: *"It's drinking, not heat, that drives crime."*
Using public data, we built a panel of **14 Korean provinces × 10 years (2013–2022, n = 140)**.

## Data
| Role | Variable | Source |
|---|---|---|
| X | High-risk drinking rate (age-standardized) | KDCA Community Health Survey |
| Y | Alcohol-related crime per 100,000 | Korean National Police Agency |
| Control | Annual mean temperature | KMA |
| Control | Unemployment rate | Statistics Korea |
| Control | Entertainment bar density | MOIS business licenses |
| Placebo | Non-alcohol crime (theft, fraud, embezzlement) | Korean National Police Agency |

## Methods
1. **Welch t-test**: high- vs low-drinking region-years
2. **Multiple regression** with region and year fixed effects
3. **Double machine learning (DML)**: Lasso, boosting, random forest
4. **Placebo test** on non-alcohol crime
5. **Robustness checks**: pre-COVID years (2013–2019) and n = 160

## Key finding
Once the shared nationwide trend was removed, the drinking effect fell from
**β = 21.2 to 1.4 (p = 0.76)**. Provinces that drank more than the national
average did not see crime rise more.
This is a regional-level result, not a claim about individuals (ecological fallacy).
