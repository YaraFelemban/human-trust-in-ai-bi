# Human Trust in AI Systems: Business Intelligence Project

How much do people trust AI answers, and when do they check them? This Power BI project prepares and analyzes about 1,000 user–AI interactions to answer that for two audiences: everyday AI users and the developers who build AI systems.

Team project for MIS 473 Business Intelligence, King Abdulaziz University, Spring 2026.

**[Open the live Power BI report](https://app.powerbi.com/view?r=eyJrIjoiMDRkMTBhNzAtNTczNS00YmM4LWFhZTUtMThkNmI5MTQ1NmQ0IiwidCI6IjJkMzE5NGUzLTE2NTQtNDZiZC1iYWUyLWFkMzdiYTExYjBhZSIsImMiOjl9)**

## The short answer

- **People trust AI a lot.** The average trust score is 7.9 out of 10.
- **Sources matter.** Answers with cited sources scored 8.3 for trust, and answers without scored 7.5.
- **Not everyone checks.** 62.8% of users fact-checked the answer and 37.2% did not.
- **The AI sounds slightly surer than it is.** Average confidence is 72.0% and average accuracy is 70.0%.

## Why it matters

Trusting a wrong answer can lead to a bad decision, and doubting a right one wastes time. The goal is trust that matches how good the answer really is. That is what "trust calibration" means in this project.

## Data

[Human Trust Levels in AI Systems](https://www.kaggle.com/datasets/shaistashahid/human-trust-levels-in-ai-systems) (Kaggle). About 1,000 rows and 23 columns. Each row is one interaction: the AI model and question type, features of the answer (confidence, citations, hedging words, disclaimers, detail level), the user's profile (age, education, digital literacy, AI familiarity) and the outcome (trust score, fact-checking, verification time, answer accuracy, skepticism).

## Questions

| AI users dashboard | AI developers dashboard |
| --- | --- |
| Do users who know AI well rely on it more? | Which AI model is used most? |
| Does trust level affect whether users fact-check? | Which models give more accurate answers? |
| Does shorter verification time go with higher trust? | How do disclaimers affect users? |
| How does AI confidence relate to trust? | How do hedging words affect trust? |
| How does digital literacy affect trust? | Do cited sources make trust better calibrated? |
| Are answers with cited sources more accurate? | Does answer detail lead to over-trust? |
| Do users trust answers that match their beliefs more? | Does subject expertise affect calibration? |
| Do hedging words affect trust calibration? | Does accuracy affect user skepticism? |

**KPIs:** average trust score, fact-checking rate, average answer accuracy, average AI confidence.

## Data quality and preparation (Power Query)

- **Quality check:** completeness, accuracy, consistency, timeliness and validity. Two columns had missing values.
- **Missing values:** `belief_alignment_status` filled with the mode; `fact_check_method_used` filled with "Not specified" where no check was done.
- **Data types:** True/False columns converted to 1/0 for analysis.
- **Normalization:** response character count scaled to 0–1.

### New features

| Feature | How it was built |
| --- | --- |
| Response complexity | Simple, Moderate or Complex, from character count quartiles (280 and 580) and answer detail level |
| Decision risk level | Low, Moderate or High Risk, from decision importance and urgency |
| Transparency score | 0–3, sum of cited sources, hedging words and disclaimer flags, binned into Low, Moderate and High |
| Age segment | Six age brackets grouped into Young Adult (18–34), Middle Age (35–54) and Senior (55+) |

| Response complexity | Decision risk |
| --- | --- |
| ![Response complexity](docs/feature-response-complexity.png) | ![Decision risk](docs/feature-decision-risk.png) |

| Transparency | Age segment |
| --- | --- |
| ![Transparency](docs/feature-transparency.png) | ![Age segment](docs/feature-age-segment.png) |

## Dashboards

The two audiences need different things, so each one has its own dashboard. [Open the live dashboards in Power BI](https://app.powerbi.com/view?r=eyJrIjoiMDRkMTBhNzAtNTczNS00YmM4LWFhZTUtMThkNmI5MTQ1NmQ0IiwidCI6IjJkMzE5NGUzLTE2NTQtNDZiZC1iYWUyLWFkMzdiYTExYjBhZSIsImMiOjl9)

### AI users dashboard

For everyday users who want to know when to trust an answer and when to check it.

![AI users dashboard](docs/dashboard-ai-users.png)

What it shows:

- **Trust falls as the decision gets more important,** from about 8.5 for low-importance decisions to about 7.1 for critical ones.
- **Experience makes people more careful.** First-time users give about 8.3, and experts about 7.6.
- **The topic matters.** Answers are most accurate for math (90%) and coding (85%), and least accurate for financial advice (52%) and opinion questions (39%).
- **Blind trust means no checking.** Of the 372 users who did not fact-check, 264 were in the "Blind Trust" group.
- **People check in many ways.** Asking a colleague (92), asking an expert (84) and searching Google (83) were the most common.

### AI developers dashboard

For the people who build AI systems and want to see where answers are weak and what builds trust. It can be filtered by AI model and age group.

![AI developers dashboard](docs/dashboard-ai-developers.png)

What it shows:

- **The models are close.** Average accuracy for all six is between about 68% and 71%.
- **The question type matters more than the model.** Accuracy drops by about 50 points from math to opinion questions, for every model.
- **Cited sources go with higher trust:** 8.3 with sources and 7.5 without.
- **Longer answers are not trusted more.** Trust stays between about 7.5 and 8.2 at every length, with no clear pattern.

## What each audience can take from it

| AI users | AI developers |
| --- | --- |
| Always check answers about money, law, health and current events | Show sources, since they go with higher trust |
| Look for sources before relying on an answer | Warn users on topics where accuracy is low |
| Be extra careful if you are new to AI | Bring the stated confidence closer to the real accuracy |

## Limits

- This is one public dataset of about 1,000 interactions, so the results may not fit every user or model.
- The charts compare averages. They show links and don't prove what causes trust.
- Small gaps, such as those between the models, were not tested for significance.

## Files

| File | Contents |
| --- | --- |
| `docs/dashboard-ai-users.png` | The AI users dashboard |
| `docs/dashboard-ai-developers.png` | The AI developers dashboard |
| `docs/feature-*.png` | The new features built in Power Query |

## Tools

Power BI Desktop, Power Query, DAX

## My role

Team project. I worked on the data preparation in Power Query and built the Power BI dashboards.
