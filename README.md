# Who Survived the Titanic? An Exploratory Data Analysis

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/wasimciit/titanic_eda/blob/main/titanic_eda.ipynb)

> **Survival was driven by sex first and class second, and the two interact.**
> First-class women survived at **97%**. Third-class men survived at **14%**. Third-class women survived at only **50%**, no better than a coin flip.

![Survival rate by class, sex and age](images/class_sex_heatmap.png)

## The question
Survival on the Titanic was not random. Which factors drove it, and how do they interact?

## Approach
This is an end-to-end EDA on the raw passenger manifest (891 passengers). The cleaning decisions are the core of the project.

| Problem | What I did | Why |
|---|---|---|
| `age` missing (20%) | Tested whether it was missing at random. It wasn't: third class is missing age ~2x more often than first class (28% vs 14%). Imputed with the **median age by title × class**, with titles extracted from names via regex. | A global mean would bias results and create a spike at ~30. I validated that the distribution was preserved (mean 29.7 → 29.1). |
| `cabin` missing (77%) | No imputation. Engineered `has_cabin` and `deck` instead. | Too sparse to fill; the missingness itself is informative because it tracks ticket class. |
| Fare outliers (116 flagged by IQR) | Kept them, then used **fare per person** and a **log transform**. | They are real first-class fares. The top three fares (£512) are one shared ticket, which inflates the per-ticket value. |
| 15 zero-fare rows | Flagged, not dropped. | Probably crew or guests, not data errors. |
| Raw fields | Engineered `title`, `family_size`, `family_group`, `age_group`, `ticket_size`. | Turns raw strings and counts into features with signal. |

Findings were then checked with chi-square tests and Cramér's V as the effect size, not just charts.

## Key findings

**1. Sex was the strongest predictor, and class changed how much it mattered.**
Women survived at 74% and men at 19% overall (Cramér's V = 0.54). But first- and second-class women survived at 92–97%, while third-class women survived at only 50%.

**2. Children were protected, adult men were not.**
Children aged 12 or under survived at ~58%, and boys did about as well as girls. Male survival then drops below 10% for teenage boys and stays low for adult men.

![Survival rate by factor](images/survival_by_factor.png)

**3. Many "effects" are really ticket class in disguise.**
Cabin, fare, and port of embarkation all look predictive, but largely because they proxy for class. For example, Cherbourg's survival edge over Southampton shrinks from ~22 points (55% vs 34%) to ~10 points (69% vs 59%) once you look only at first class, since 51% of Cherbourg passengers were first class.

**4. Small families did best.**
Families of 2–4 survived at 55–72%, passengers travelling alone at 30%, and families of 5+ far lower.

![Family size and survival](images/family_size.png)

**5. Missing data was itself a finding.**
Cabin and age were not missing at random, and both are concentrated in lower classes.

## Repository structure
```
titanic_eda/
├── images/                   # figures used in this README
├── titanic_eda.ipynb         # cleaning, outliers, visualisation, statistics
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

## How to run
```bash
git clone https://github.com/wasimciit/titanic_eda.git
cd titanic_eda
pip install -r requirements.txt
jupyter notebook titanic_eda.ipynb
```
The notebook loads the data directly from a public URL, so no manual download is needed. You can also click the **Open in Colab** badge at the top.

## Tech stack
Python · pandas · NumPy · Matplotlib · seaborn · SciPy

## Limitations and next steps
- This is the 891-passenger sample and excludes most crew, so conclusions describe these passengers, not everyone aboard.
- The associations are observational. Lifeboat access and cabin location are unmeasured confounders.
- Age imputation adds uncertainty. A sensitivity check that drops rows with missing age is a worthwhile follow-up.
- `has_cabin` may partly reflect how records were compiled (cabins were more likely known for survivors), so treat its importance cautiously.

## Author
**Wasim** · [GitHub](https://github.com/wasimciit) · [LinkedIn](https://www.linkedin.com/in/muhammadwaseem02/)

## License
MIT

