# SpaceX Falcon 9 Launch Analysis

An end-to-end data science project analysing SpaceX Falcon 9 launches: collecting launch data, exploring what drives first-stage landing success, and building machine-learning models to predict whether a booster will land successfully.

## Pipeline

The notebooks follow the full workflow, in order:

1. **Data Collection (API)** — launch records from the SpaceX REST API
2. **Web Scraping** — Falcon 9 launch history scraped from Wikipedia
3. **Data Wrangling** — cleaning, feature engineering, and labelling landing outcomes
4. **EDA with SQL** — exploratory queries on launch sites, payloads, and success rates
5. **EDA with Visualisation** — relationships between payload mass, orbit, launch site, and landing success
6. **Launch Site Locations (Folium)** — interactive maps of launch sites and their proximity to coastlines, cities, and transport
7. **Interactive Dashboard (Plotly Dash)** — `spacex_dash_app.py`: explore success rates by launch site and payload range
8. **Machine Learning Prediction** — classification models (logistic regression, SVM, decision tree, k-NN) tuned with cross-validation to predict first-stage landing success

A capstone presentation summarising the project is included as a PDF.

## Tech stack

Python · pandas · NumPy · SQL · Matplotlib · Seaborn · Folium · Plotly Dash · scikit-learn

## About

Built by [Thirumurugan](https://github.com/ThiruMath) — Mathematics Subject Matter Expert (M.Sc. Mathematics) with a data science background (Python, SQL, ML).
