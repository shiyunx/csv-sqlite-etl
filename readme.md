## CSV to SQLite ETL: App Store
A beginner-friendly ETL pipeline built using Python, Pandas, and SQLite. The project extracts raw data, cleans and transforms the dataset, and loads the processed data into a SQLite database to generate a table of top-rated apps for analysis.

**ETL Pipeline**

```
Raw data csv --> Extract --> Transform --> Load --> Verify database 
```

1. Extract: read & check `app_store.csv`

2. Transform: data cleaning, filter, sort & save as `top_apps.csv`

3. Load: transformed data into sqlite database and create table in `app_store.db`

4. Run pipeline: etl

5. Sql validation: check the sql queries from sqlite database

**Tools**
- Python (pandas)
- Sql (sqlite)

**Resource**
- [Apple AppStore Apps (Kaggle)](https://www.kaggle.com/datasets/gauthamp10/apple-appstore-apps)