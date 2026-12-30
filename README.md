# Whose voices show up in the NYC School Survey?

**2012 · 1,667 schools · Raghad Aljbawi · Yasmeen AI**

[Explore the analysis and charts](./Schools.ipynb) · [View the survey data](./General_Education_School.csv)

Before comparing school environments, I wanted to know who had answered the survey. A school can receive strong ratings while only a small share of families have had their say.

## Participation across school settings

The notebook compares response rates by respondent group, school type and borough. These examples come from different groups, so each percentage has its own denominator.

| Respondents | School setting | Response rate |
| --- | --- | ---: |
| Parents | Early childhood schools | 76% |
| Parents | YABC programs in Manhattan | 4% |
| Parents | YABC programs in Staten Island | 11% |
| Students | Middle schools | 94% |
| Students | YABC programs in Manhattan | 44% |
| Teachers | YABC programs in Staten Island | 100% |

In Staten Island’s YABC programs, the reported teacher and parent response rates differed by **89 percentage points**. A follow-up question for a school team is whether the timing and format of the survey made it equally accessible to both groups. The figures alone cannot explain the gap. Small program groups also warrant a check of the underlying counts.

## School environment

The analysis reports a Safety & Respect score of **8.75** for early childhood schools in the Bronx. For combined middle/high schools, the Communication & Engagement score was **6.75 in Brooklyn**, compared with **6.99** for that school type overall.

Parent participation was positively associated with both indicators (correlations around **0.50**). These school-level relationships cannot establish whether higher participation improves ratings or whether families who feel connected to school are more likely to respond.

## How I worked with the data

I converted response percentages to decimals, compared groups by borough and school type, and examined correlations. Communication and engagement were closely related (about **0.95**), so I also explored a combined score. The notebook uses Python, pandas, NumPy, Matplotlib and Seaborn.

## Questions for further research

Work schedules, student age and family responsibilities could affect who responds. Testing those explanations would require additional information from families and students, especially those who did not respond.
