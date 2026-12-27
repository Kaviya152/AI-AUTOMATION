# AI-Powered Influencer Discovery & Campaign Analytics Automation

An end-to-end, production-style data mining, ETL automation, machine learning, and interactive analytics platform built for influencer marketing agency workflows (such as CollabAdda).

> **Disclaimer:** This is an independent portfolio project, not an official CollabAdda product.

---

## Business Problem & Use Case

Marketing agencies evaluating creators and brand campaigns often rely on fragmented spreadsheets, manual profile lookups, and inconsistent engagement formulas. This platform automates:
- **Creator Discovery:** Collects public channel statistics via YouTube Data API v3 (or clearly labeled offline demo data when no API key is provided).
- **Ethical Web Scraping:** Extracts structured public directory listings with `robots.txt` verification, rate limiting, timeouts, and exponential backoff (or local demonstration HTML mode).
- **Automated ETL & Data Quality:** Cleans, validates, deduplicates, and loads data into SQLite, CSV, and JSON with automated quality reports.
- **Campaign Analytics:** Evaluates 500 real brand-page posts from the UCI Facebook Metrics dataset (paid vs. organic, post types, best posting times).
- **AI & Machine Learning:** Segments creators (K-Means), flags unusual engagement patterns for human review (Isolation Forest), and models pre-publish campaign interactions (Random Forest) without target leakage.
- **Interactive Dashboard:** 9-page Streamlit + Plotly application for agency teams.

---

## Architecture Diagram

```mermaid
flowchart LR
    A[UCI Facebook Metrics\nID 368 / CC BY 4.0] --> E[ETL Pipeline\nsrc/pipeline/etl.py]
    B[YouTube Data API v3\nor Offline Demo JSON] --> E
    C[Ethical Web Scraper\nLocal Demo or Permitted HTML] --> E
    E --> F[Cleaning & Validation\nsrc/preprocessing/]
    F --> G[ML Models\nK-Means, Isolation Forest, RF]
    F --> H[(SQLite DB & CSV/JSON\ndata/processed/)]
    G --> H
    H --> I[Streamlit 9-Page Dashboard\napp.py + pages/]
```

---

## Folder Structure

```text
AI-Influencer-Discovery-Automation/
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
├── .env.example
├── LICENSE
├── config/
│   └── settings.py
├── data/
│   ├── raw/
│   ├── processed/
│   └── sample/
├── src/
│   ├── ingestion/
│   │   ├── uci_loader.py
│   │   ├── youtube_api.py
│   │   ├── web_scraper.py
│   │   └── file_loader.py
│   ├── preprocessing/
│   │   ├── cleaning.py
│   │   ├── validation.py
│   │   └── feature_engineering.py
│   ├── analytics/
│   │   ├── engagement.py
│   │   ├── campaign_analysis.py
│   │   └── creator_scoring.py
│   ├── ml/
│   │   ├── clustering.py
│   │   ├── anomaly_detection.py
│   │   └── regression.py
│   ├── database/
│   │   └── sqlite_store.py
│   ├── pipeline/
│   │   └── etl.py
│   └── utils/
│       ├── logger.py
│       └── dashboard_data.py
├── pages/
│   ├── 01_Overview.py
│   ├── 02_Creator_Discovery.py
│   ├── 03_Engagement_Analytics.py
│   ├── 04_Recommendations.py
│   ├── 05_Campaign_Analytics.py
│   ├── 06_ML_Insights.py
│   ├── 07_Data_Quality.py
│   ├── 08_Data_Collection.py
│   └── 09_Export_Reports.py
├── tests/
├── scripts/
│   ├── download_data.py
│   └── run_pipeline.py
├── docs/
│   ├── architecture.md
│   ├── data_sources.md
│   └── methodology.md
├── models/
├── reports/
└── logs/
```

---

## Dataset Sources & Licenses

1. **UCI Machine Learning Repository — Facebook Metrics (Real Data)**
   - **Dataset ID:** 368 | **Records:** 500 real social media posts | **License:** CC BY 4.0
   - **DOI:** `10.24432/C5QK55`
   - **URL:** https://archive.ics.uci.edu/dataset/368/facebook+metrics
   - **Attribution:** Moro, S., Rita, P., & Vala, B. (2016). *Facebook Metrics* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5QK55
   - *Note:* Kept strictly separate from creator discovery tables (`uci_campaign_posts` vs. `creators_scored`).

2. **Creator Discovery Data**
   - **Live Mode:** YouTube Data API v3 (`YOUTUBE_API_KEY` environment variable).
   - **Offline Demo Mode (Default):** `data/sample/demo_creators.json` (12 sample profiles clearly labeled `offline_demo_sample`).

---

## Technology Stack

Python 3.13, Pandas, NumPy, Requests, BeautifulSoup4, Scikit-learn, Streamlit, Plotly, SQLite, Pytest, Python-dotenv, ucimlrepo, Joblib.

---

## Installation (Windows 11 & VS Code)

```powershell
# 1. Open the project folder in VS Code
cd AI-Influencer-Discovery-Automation

# 2. Create and activate a virtual environment
python -m venv .venv
.venv\Scripts\Activate.ps1

# 3. Install dependencies
pip install -r requirements.txt

# 4. (Optional) Configure environment variables
copy .env.example .env
# Edit .env to add YOUTUBE_API_KEY if you want live YouTube API collection
```

---

## Execution Commands

```powershell
# Run the complete ETL + ML pipeline (offline demo mode by default)
python scripts/run_pipeline.py

# Launch the 9-page Streamlit dashboard
streamlit run app.py

# Run the automated Pytest suite
pytest -v
```

---

## Machine Learning Methodology & Observed Evaluation Results

All results below are from an actual run (`RANDOM_SEED = 42`):

| Model | Purpose | Dataset / Split | Observed Metrics |
|---|---|---|---|
| **K-Means Clustering** | Segment creators into behavioral tiers | 12 creator profiles (`k=3`) | Silhouette Score: `0.4942`, Inertia: `6.14` |
| **Isolation Forest** | Flag unusual engagement ratios for human review | 12 creator profiles (`contamination=0.1`) | `2` profiles flagged (`Unusual Pattern (Review)`) |
| **Random Forest Regressor** | Predict `total_interactions` using **pre-publish** features only | UCI Facebook Metrics (400 train / 100 test) | MAE: `143.69`, RMSE: `236.37`, R²: `-0.0313` |

> **Target Leakage Prevention:** Post-publication outcomes (`like`, `comment`, `share`, `lifetime_post_total_reach`, `lifetime_post_total_impressions`, `lifetime_engaged_users`) are excluded from the regression model. The low R² honestly demonstrates that pre-publish metadata alone (post type, weekday, hour, paid flag, page likes) does not strongly predict exact interaction counts without creative content features.

> **Anomaly Disclaimer:** Isolation Forest flags statistical outliers for analyst review and **never** labels them as proven fraud.

---

## Data Quality Checks & Test Results

- **UCI Facebook Metrics:** 500 rows, 0 duplicates, 6 missing values imputed, `100.00%` completeness, schema validation passed.
- **Creator Profiles:** 12 rows, 0 duplicates, `100.00%` completeness, schema validation passed.
- **Automated Tests:** `pytest -v` — **16 passed** covering cleaning, validation, zero-denominator metrics, mocked YouTube API parsing & 403 error handling, `robots.txt` & HTML scraping, and end-to-end ETL.

---

## Ethical Data Collection Practices

- Checks `robots.txt` before any live HTTP scraping.
- Enforces request timeouts, rate limiting, and exponential backoff retries.
- Never collects personal contact information (emails, phone numbers).
- Never bypasses logins, CAPTCHAs, or access controls.
- Never hardcodes API keys or commits `.env` secrets.

---

## Limitations & Future Improvements

- **Limitations:** Pre-publish UCI features lack post creative text/visual embeddings; offline demo creator pool has 12 sample profiles unless `YOUTUBE_API_KEY` is supplied; no private audience demographics or ROI/conversion fields are fabricated.
- **Future Improvements:** Add NLP sentiment/topic features for post captions, integrate scheduled GitHub Actions with encrypted secrets, and add multi-platform API connectors (Instagram Graph API for authorized business accounts).

---

## Author

Portfolio Project — AI-Powered Influencer Discovery & Campaign Analytics Automation.
Licensed under the [MIT License](LICENSE).
