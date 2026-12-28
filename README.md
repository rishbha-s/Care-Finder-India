# Care Finder India

An explainable healthcare facility recommendation system that helps users identify relevant healthcare facilities across India using service-specific evidence, geographic proximity, and transparent ranking.

Developed at the **Carnegie Mellon University × Databricks Fall 2026 Datathon**.

## Project Overview

Healthcare directories often contain incomplete, inconsistent, or ambiguous information about medical services. Care Finder India addresses this challenge by analyzing 10,088 healthcare facility records, evaluating textual evidence, identifying data quality issues, and recommending facilities based on documented capabilities and geographic proximity.

The project combines data engineering, NLP, geospatial analysis, and explainable recommendation techniques within an interactive Streamlit application.

## Key Features

- **Hospital Finder:** Location-based search across seven medical service categories.
- **Smart Ranking:** Evidence-based facility ranking within a 60 km radius.
- **Evidence Analysis:** Identification of direct, insufficient, conflicting, and misattributed service claims.
- **Interactive Maps:** Geospatial visualization of healthcare facilities.
- **Hospital Comparison:** Side-by-side comparison of evidence, distance, and ranking scores.
- **Emergency Care Discovery:** Specialized searches for documented emergency care capabilities.

## Methodology

1. **Data Processing:** Explored, cleaned, and processed 10,088 healthcare facility records using PySpark and Databricks.
2. **Data Quality:** Investigated record inconsistencies, location accuracy, and service attribution.
3. **NLP Experimentation:** Explored regex matching, sentence embeddings, zero-shot NLI, and hybrid rule-based approaches.
4. **Model Evaluation:** Compared evidence classification methods across 224 statements in two evaluation datasets.
5. **Recommendation Engine:** Developed an explainable ranking system incorporating service evidence, evidence detail, and geographic proximity.
6. **Deployment:** Integrated the pipeline into an interactive Streamlit application using Databricks SQL Warehouse and Unity Catalog.

## System Architecture

```mermaid
flowchart TD
    A[Virtue Foundation Dataset] --> B[PySpark Data Processing]
    B --> C[Data Quality and Evidence Audit]
    C --> D[Unity Catalog]
    D --> E[Databricks SQL Warehouse]
    E --> F[Evidence and Geographic Filtering]
    F --> G[Explainable Ranking Engine]
    G --> H[Streamlit Application]
    C --> I[NLP Experiments]
    I --> J[Model Evaluation and Error Analysis]
```

## Explainable Ranking

| Ranking Component | Maximum Points |
|---|---:|
| Direct Service Evidence | 60 |
| Evidence Detail | 15 |
| Geographic Proximity | 25 |
| **Total** | **100** |

## Results

The following results were obtained on the additional validation dataset of 140 evidence statements.

| Model | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Regex Baseline | 65.4% | 100% | 79.1% |
| Zero-shot NLI | 39.0% | 94.1% | 55.2% |
| Hybrid Approach | 40.0% | 94.1% | 56.1% |

The regex baseline outperformed the more complex NLP approaches on the additional validation dataset, highlighting the importance of domain-specific rules, baseline comparisons, model generalization, and error analysis.

The evaluation measures textual evidence classification against AI-assisted, manually reviewed labels, not verified healthcare service availability. The deployed application uses explainable rule-based matching and geographic checks.

## Technology Stack

- **Languages:** Python, SQL
- **Data Engineering:** PySpark, Databricks, Unity Catalog
- **Data Analysis:** Pandas
- **NLP:** Regular Expressions, Sentence Transformers, BART-MNLI, Hugging Face
- **Model Evaluation:** Scikit-learn
- **Geospatial Analysis:** Geoapify, Haversine Distance
- **Application and Visualization:** Streamlit, PyDeck
- **Deployment:** Databricks Apps, SQL Warehouse

## Repository Structure

```text
Care-Finder-India/
├── app.py
├── app.yaml
├── requirements.txt
├── requirements-dev.txt
├── Care_Finder_India_Final_Submission.ipynb
├── notebooks/
├── data/
├── assets/
└── README.md
```

## Getting Started

The complete application requires Databricks authentication, SQL Warehouse access, and the corresponding Unity Catalog facility table.

Selected evaluation metrics can be reproduced locally using the saved predictions and evaluation CSVs.

All notebooks were developed and tested in Databricks using Serverless Compute, Unity Catalog and Databricks SQL Warehouse. Notebook outputs have been cleared for repository cleanliness. Reproducing the pipeline requires access to the original dataset and the appropriate Databricks environment.

## Limitations

The system relies on recorded healthcare information and does not independently verify clinical capabilities or real-time service availability. Geographic distances represent straight-line distances rather than road travel times.

## Acknowledgments

Carnegie Mellon University, Databricks, Virtue Foundation, and our Datathon team.
