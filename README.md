<h1 align="center">Future Workforce Intelligence</h1>
<p align="center"><strong>Employee Attrition Prediction &amp; Skills Gap Analysis</strong><br>Developed by Team NEXORA</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-245885?style=flat-square&amp;logo=python&amp;logoColor=white">
  <img alt="Power BI" src="https://img.shields.io/badge/Power_BI-F3C32F?style=flat-square">
  <img alt="Machine Learning" src="https://img.shields.io/badge/Machine_Learning-6845A3?style=flat-square">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-B64E12?style=flat-square&amp;logo=scikitlearn&amp;logoColor=white">
  <img alt="XGBoost" src="https://img.shields.io/badge/XGBoost-9F3148?style=flat-square">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-007D71?style=flat-square&amp;logo=fastapi&amp;logoColor=white">
</p>

A workforce analytics project combining machine learning and Power BI to predict employee attrition, analyze skill gaps, and explore future workforce trends.

**[Power BI report](dashboard/future-workforce-intelligence.pbix) · [Technical report](docs/technical-report.pdf) · [Presentation](docs/project-presentation.pptx) · [Model results](#model-performance) · [Local setup](#getting-started)**

## Live demos

| Demo | What to try |
| --- | --- |
| [Employee Attrition Risk Prediction ↗](https://youssef-mohamed-prog.github.io/ttrition-project/) | Select a sample employee to compare three risk estimates and inspect the factors behind them. |
| [Solo Leveling · AI Career Assistant ↗](https://hr-assistant-vw2d.onrender.com/) | Ask in Arabic about a career path, the skills it requires and what to study first. |

The screenshots below also let you explore the project without starting the hosted services.

## Project overview

The project brings together workforce records, occupational requirements and labor market projections. The Power BI report includes six analytical pages, a home page and an AI workforce assistant. The prediction service uses the synthetic IBM HR dataset. The skills analysis connects job roles to O*NET occupations and World Economic Forum (WEF) trends.

## Project objectives

- Describe workforce demographics and analyze factors associated with employee attrition.
- Compare three classifiers for identifying employees at risk of leaving.
- Explore job roles, tasks, skills and technology requirements.
- Identify potential training needs by comparing occupational profiles with projected skill trends.
- Help users explore career paths and plan their learning.

## My contribution

As a member of **Team NEXORA**, I analyzed **1,470 synthetic IBM HR records** in Excel and designed the **Skill Gap & Reskilling** page in Power BI. I visualized gaps by role and skill to help identify potential training priorities.

[View my dashboard page](assets/dashboards/06-skill-gap-reskilling.jpg)

## Data sources

| Source | Coverage | Use |
| --- | --- | --- |
| [IBM HR Analytics](data/ibm/) | 1,470 synthetic records, 35 original columns | Workforce analysis and attrition prediction |
| [O*NET](data/onet/) | Occupations, skills, tasks and technologies | Occupational requirements |
| [WEF · Future of Jobs Report 2025](data/wef/) | Employment trends and changing skill demand | Future workforce planning |

## Data preparation

1. **Clean.** Inspect missing values and duplicate records, remove unnecessary columns and standardize names and formats.
2. **Transform.** Prepare categorical variables, calculated features and employee groups with Python and Power Query.
3. **Integrate.** Use [role and skill mappings](data/mappings/) to link the HR, occupational and labor market data.

## Data pipeline

```mermaid
flowchart TD
    A["IBM HR records"] --> B["Prepared HR data"]
    B --> C["Three attrition models"]
    C --> D["FastAPI predictions"]
    B --> E["Power BI workforce analysis"]
    D --> E
    B --> F["Role and skill mapping"]
    G["O*NET occupations"] --> F
    H["WEF trends"] --> F
    F --> I["Power BI skills analysis"]
```

## Tools and technologies

| Area | Tools | Use |
| --- | --- | --- |
| Analysis | Excel, Python, pandas, SQL | Explore, clean and query workforce data |
| Reporting | Power Query, Power BI, DAX | Transform data, model relationships and calculate indicators |
| Machine learning | scikit-learn, XGBoost | Train and evaluate classifiers |
| Applications | FastAPI, Python, HTML, JavaScript | Serve predictions and provide the interactive interfaces |
| Collaboration | GitHub | Track changes and share project files |

## Dashboard overview

| Page | Question |
| --- | --- |
| 01 · Workforce Overview | How are employees distributed across roles and departments? |
| 02 · Attrition Analysis | How do turnover rates vary by role, satisfaction and overtime? |
| 03 · Attrition Risk (ML) | Where do the three models agree or disagree? |
| 04 · Job & Skills Intelligence | What tasks, skills and technologies do occupations require? |
| 05 · Future Skills & Technology Trends | Which skills and job categories are rising or declining? |
| 06 · Skill Gap & Reskilling | Which roles and skills could benefit from further training? |

## Dashboard preview

### 01 · Workforce Overview

The dashboard shows employee count, average age, monthly income and tenure, with breakdowns by job role, age, department, job level and gender.

![Workforce Overview with 1,470 employees and nine job roles](assets/dashboards/01-workforce-overview.jpg)

<details>
<summary><strong>02 · Attrition Analysis</strong></summary>

Compare departures and attrition rates by department, job role, overtime status and job satisfaction.

![Attrition analysis by department, role, overtime and satisfaction](assets/dashboards/02-attrition-analysis.jpg)
</details>

<details>
<summary><strong>03 · Attrition Risk (ML)</strong></summary>

Select a sample profile, compare predictions, then inspect the factors that raised or lowered each estimate.

![Three model predictions for a sample employee](assets/dashboards/03-attrition-risk.jpg)

![Risk factors and suggested follow-up questions](assets/dashboards/03-risk-factors.jpg)

![Agreement matrix comparing feature effects across the three models](assets/dashboards/03-model-comparison.jpg)
</details>

<details>
<summary><strong>04 · Job &amp; Skills Intelligence</strong></summary>

Explore skill importance, required levels, technology and tasks for each occupation.

![O*NET job profiles with skills, technologies and tasks](assets/dashboards/04-job-skills-intelligence.jpg)
</details>

<details>
<summary><strong>05 · Future Skills &amp; Technology Trends</strong></summary>

Compare projected job growth and decline, the ranking of core skills and global technology trends.

![Future workforce trends and rising skills](assets/dashboards/05-future-skills.jpg)
</details>

<details>
<summary><strong>06 · Skill Gap &amp; Reskilling</strong></summary>

The role-by-skill matrix highlights potential gaps across nine job roles. Filters narrow the comparison by department, role, trend and gap level.

![Skill gap scores by role and skill with a comparison matrix](assets/dashboards/06-skill-gap-reskilling.jpg)
</details>

## Machine learning models

Three classifiers estimate attrition risk from the IBM HR data. Logistic Regression provides a linear baseline, Random Forest combines decision trees and XGBoost builds trees sequentially through gradient boosting.

## Model performance

The [technical report](docs/technical-report.pdf) documents these evaluation results on pages 11–13. The decision thresholds come from the [model configuration](attrition-prediction/powerbi/models/meta.json).

| Model | Threshold | Recall | Precision | F1 score | ROC-AUC |
| --- | ---: | ---: | ---: | ---: | ---: |
| Logistic Regression | 0.45 | 0.511 | **0.522** | **0.516** | **0.816** |
| Random Forest | 0.20 | **0.596** | 0.378 | 0.463 | 0.783 |
| XGBoost | 0.10 | **0.596** | 0.452 | 0.514 | 0.810 |

**Why these metrics?** Only 16.1% of records belong to the attrition class. Predicting that everyone stays would achieve 83.9% accuracy while missing every departure. At the selected thresholds, XGBoost matched Random Forest's recall with fewer false positives. Logistic Regression had the highest precision, F1 score and ROC-AUC.

## Solo Leveling · AI career assistant

The Arabic chat interface helps users explore jobs, learning resources, skills and labor market trends. In the team demonstration, a user asked about AI career paths. The assistant explained the differences between machine learning engineering, data science and research, then covered relevant mathematics and programming skills.

![Arabic chat showing an introductory explanation of artificial intelligence](assets/ai-assistant/chat.jpg)

<details>
<summary><strong>Explore the detailed answer and career paths</strong></summary>

![Response explaining machine learning and deep learning](assets/ai-assistant/response.jpg)

![Discussion of career paths and skills](assets/ai-assistant/career-guidance.jpg)
</details>

## Results and key insights

| Finding | Evidence |
| --- | --- |
| Workforce | Average age was 37 years and average tenure was 7.01 years. |
| Attrition | 237 of 1,470 employees left (16.1%). |
| Overtime | Attrition was 30.5% among employees who worked overtime (127/416) and 10.4% among those who did not (110/1,054). |
| Roles and departments | Sales Representatives had the highest role-level rate (39.8%). Sales had the highest department-level rate (20.6%). |
| Occupational data | 910 occupations have skill data. The source includes 18,838 tasks and 8,753 distinct technologies. |
| Future skills | 24 of 26 skills showed rising demand. AI and big data ranked first. |
| Skills gap | The dashboard compared 21 skills. Its overall average gap was 15.5/100. Four high-gap roles covered 496 employees. |
| Training priorities | Human Resources had the highest average role gap (17.9). Programming had the largest skill gap (20.9). |

## Recommendations

Investigate overtime patterns within each job role, review retention practices for sales representatives and validate the estimated skills gaps with employees before setting training priorities.

## Repository structure

| Path | Contents |
| --- | --- |
| [attrition-prediction/](attrition-prediction/) | API, trained models, DAX tools, HTML interface and sample records |
| [ai-assistant/](ai-assistant/) | Career assistant and configuration notes |
| [dashboard/](dashboard/) | Power BI report |
| [data/](data/) | IBM, O*NET, WEF and mapping tables |
| [docs/](docs/) | Technical report and slides |
| [assets/](assets/) | Dashboard and chat previews |

## Getting started

Download the repository ZIP or clone it using **Code → HTTPS**. Run the following commands from the extracted project root. You can use each component independently.

### Power BI report

Open [the PBIX file](dashboard/future-workforce-intelligence.pbix) in Power BI Desktop. Before refreshing, use **Transform data** to check the source paths. The [Power Query guide](docs/power-query.md) maps all 19 queries to the local CSV files. The embedded services use hosted endpoints. Starting a local server does not change those URLs.

### Prediction API

Use Python 3.13. In Windows PowerShell, run the following commands.

```powershell
cd attrition-prediction
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn app:app --port 7860
```

Open [API documentation](http://127.0.0.1:7860/docs) to inspect the request format. See the [API guide](attrition-prediction/README.md) and [three sample records](attrition-prediction/test-employees.csv). The service loads the supplied fitted models. No retraining is required.

### AI assistant

Open a second terminal at the project root. Set `GEMINI_API_KEY` in your local environment for live responses. Keep the key out of version control.

```powershell
cd ai-assistant
python assistant.py
```

Open [the chat page](http://127.0.0.1:8000/) or [the health endpoint](http://127.0.0.1:8000/health). The [local assistant](ai-assistant/) and the hosted demo may differ in interface and model settings.

## Project limitations

The synthetic HR records illustrate associations. They cannot establish the causes of attrition. O*NET describes occupations and WEF trends are projections. Gap scores estimate potential training needs at the role level. Individual skills require direct assessment. Model scores carry uncertainty and should never serve as the sole basis for employment decisions.

## Future improvements

- Compare additional classifiers and evaluate calibration across thresholds.
- Expand model explanations and test the mapping against additional workforce datasets.
- Automate reporting checks and add continuous integration for the services.

## Team and credits

Team **NEXORA** developed this project as part of the Digital Egypt Pioneers Initiative (DEPI). The analysis draws on IBM HR Analytics, O*NET and the World Economic Forum's *Future of Jobs Report 2025*.

## License

Licensing terms for this collaborative project are pending confirmation. Third-party datasets remain subject to their respective licenses.
