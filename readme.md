## CSV to SQLite ETL: App Store
A beginner ETL (Extract, Transform, Load) pipeline using python, pandas and sqlite. The project processes raw data, cleans and transforms the dataset, and produces a table of top rated apps for analysis.

### Data Pipeline

```
raw data csv --> extract --> transform --> load --> verify
```

1. Extract: read, check & extract `app_store.csv`

2. Transform: data cleaning, transform, filter, sort & save as `top_apps.csv`

3. Load: transformed data into sqlite database and create table in `app_store.db`

4. Run Pipeline: ETL

5. Sql validation: check the sql queries from sqlite database

### Tools
- Python (pandas)
- Sql (sqlite)
- Git & Github

- Resource: [Apple AppStore Apps (Kaggle)](https://www.kaggle.com/datasets/gauthamp10/apple-appstore-apps)