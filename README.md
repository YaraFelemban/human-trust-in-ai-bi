# Human Trust in AI Systems: Business Intelligence Project

How much do people trust AI answers, and when do they check them? This Power BI project prepares and analyzes about 1,000 user–AI interactions to answer that for two audiences: everyday AI users and the developers who build AI systems.

Team project for MIS 473 Business Intelligence, King Abdulaziz University, Spring 2026.

**[Open the live Power BI report](https://app.powerbi.com/view?r=eyJrIjoiMDRkMTBhNzAtNTczNS00YmM4LWFhZTUtMThkNmI5MTQ1NmQ0IiwidCI6IjJkMzE5NGUzLTE2NTQtNDZiZC1iYWUyLWFkMzdiYTExYjBhZSIsImMiOjl9)**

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

[Open the live dashboards in Power BI](https://app.powerbi.com/view?r=eyJrIjoiMDRkMTBhNzAtNTczNS00YmM4LWFhZTUtMThkNmI5MTQ1NmQ0IiwidCI6IjJkMzE5NGUzLTE2NTQtNDZiZC1iYWUyLWFkMzdiYTExYjBhZSIsImMiOjl9)

### AI users dashboard

Average trust score, fact-checking rate and checking methods, with trust compared against decision importance, AI familiarity, hedging words and decision risk.

![AI users dashboard](docs/dashboard-ai-users.png)

### AI developers dashboard

Answer accuracy and AI confidence KPIs, accuracy by model and question type, the effect of citations and hedging words on trust, and accuracy against verification time per model. Filters by AI model and age group.

![AI developers dashboard](docs/dashboard-ai-developers.png)

### Key findings

- Average trust score is 7.9 out of 10, and 62.8% of users fact-checked the answer.
- Answers with cited sources scored higher trust (8.3) than answers without (7.5).
- Trust falls as decisions get more critical, and first-time AI users trust answers more than experts do.
- Accuracy is highest for math and coding questions (about 85 to 90%) and lowest for opinion questions (39%).

## Tools

Power BI Desktop, Power Query, DAX

## My role

Team project. I worked on the data preparation in Power Query and built the Power BI dashboards.
