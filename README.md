# Flight Fare Analysis and Preprocessing

Exploratory data analysis and feature engineering on a dataset of Indian domestic flight fares, preparing the data for price prediction.

## Dataset

The notebook loads `flights.csv` (10,683 rows × 11 columns) and a separate `Test_set.csv` (2,671 rows). Columns include airline, date of journey, source, destination, route, departure/arrival times, duration, total stops, additional info, and price. Journey dates in the data are from March–June 2019, covering routes between cities such as Delhi, Kolkata, Bangalore, Mumbai, Chennai, Cochin, and Hyderabad.

> **TODO (Mohd):** The CSV files are not in this repository (the notebook reads them from a Google Colab path, `/content/flights.csv`). Add the data files, or link to the original dataset source, so the notebook can be run by others.

## What the notebook does

- Checks data types, missing values (one missing route / total-stops value), and summary statistics for price
- Explores price by airline, source, and destination with bar, box, violin, scatter, and distribution plots
- Engineers features from the raw columns:
  - Journey day and month from the date of journey
  - Departure and arrival hour/minute
  - Flight duration split into hours and minutes
  - Total stops converted to a number (non-stop = 0, 1 stop = 1, …)
  - One-hot encoding of airline, source, and destination
- Applies the same preprocessing to the test set and splits the processed training data into train/test sets (80/20)

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Jupyter Notebook (Google Colab)

## Results

This notebook covers analysis and preprocessing; it stops after the train/test split and does not yet train or evaluate a price-prediction model, so no model performance is reported here.

> **TODO (Mohd):** Adding a baseline model (for example, linear regression and a random forest) with an error metric such as MAE/RMSE would make this a complete end-to-end project and much stronger for employers.

## How to run

1. Add `flights.csv` and `Test_set.csv` to the project (see TODO above) and update the file paths in the notebook.
2. Install the libraries: `pip install pandas numpy matplotlib seaborn scikit-learn`
3. Open `Dafeml.ipynb` in Jupyter or Google Colab and run the cells in order.

## What this project demonstrates

- Cleaning and exploring a real-world tabular dataset with pandas
- Visualising relationships between categorical variables and a target (price)
- Feature engineering from dates, times, and durations, plus one-hot encoding for modelling
