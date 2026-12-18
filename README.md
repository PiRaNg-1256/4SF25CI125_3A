# Milestone 2: EDA and Feature Engineering on Google Play Store Apps

Exploratory data analysis and feature engineering on 10,841 Google Play Store app listings: cleaning the raw data, finding patterns in ratings, installs and pricing, and building 16 new features.

## Files

| File | Description |
|---|---|
| `playstore_eda.ipynb` | The full analysis: loading, cleaning, EDA, feature engineering and conclusions, with all outputs and plots saved |
| `googleplaystore.csv` | Original dataset, unchanged (10,841 rows, 13 columns, 1.3 MB) |
| `googleplaystore_cleaned.csv` | Cleaned dataset with engineered features (9,639 rows, 28 columns) |

## Dataset

- **Source:** https://raw.githubusercontent.com/krishnaik06/playstore-Dataset/main/googleplaystore.csv (link 8 in the assignment list). It is a copy of the Kaggle dataset [Google Play Store Apps](https://www.kaggle.com/datasets/lava18/google-play-store-apps) by Lavanya Gupta, scraped from the Play Store in August 2018.
- **Domain:** mobile app marketplace. Each row is one app listing.
- **Columns:** App, Category, Rating, Reviews, Size, Installs, Type, Price, Content Rating, Genres, Last Updated, Current Ver, Android Ver. The notebook explains each one.

## Objectives

1. Load and inspect the data.
2. Find and fix missing values, duplicates, wrong data types, inconsistent categories and invalid records.
3. Explore single variables, pairs of variables and multiple variables with statistics and plots.
4. Engineer at least 10 meaningful features and validate them.
5. Document the findings, assumptions and limitations.

## Methodology

1. **Understanding:** shape, columns, data types, sample rows and memory use (7.27 MB in memory).
2. **Cleaning:**
   - Dropped 1 row whose values were shifted one column left (`Rating = 19`).
   - Dropped 483 exact duplicates, then kept the most-reviewed row for 698 apps listed more than once.
   - Converted `Reviews`, `Installs`, `Price`, `Size` and `Last Updated` from text to numbers and dates.
   - Converted sizes to MB, filled `Varies with device` with the category median and kept a flag column.
   - Dropped `Current Ver` (free-text version strings).
   - Removed 20 apps priced over $100 (mostly "I am rich" novelty apps).
   - Kept missing ratings as missing, because those apps have almost no reviews.
3. **Outliers:** IQR rule and box plots. Heavy-tailed reviews and installs are real, so they are log-transformed instead of removed.
4. **EDA:** descriptive statistics, 15+ plots (histograms, bar charts, box plots, scatter plots, heatmaps) and 14 written observations.
5. **Feature engineering:** 16 features, each checked for type, missing values, valid ranges and relevance to rating, plus a note on data leakage.

## Key findings

- 10.9% of the raw rows were repeat listings of the same app; ROBLOX appeared 9 times.
- Missing ratings are not random: unrated apps have a median of 1 review against 5,930 for rated apps.
- Ratings are high and bunched: median 4.3, and only 3.4% of rated apps are below 3 stars.
- Popularity is very unequal: the median app has 100,000 installs, 2.4% of apps have 100 million+, and the top 5 apps hold 15.1% of all reviews.
- 92.4% of apps are free. Paid apps get about 100 times fewer installs (median 1,000 vs 100,000) for a slightly higher rating (4.27 vs 4.17).
- Price and rating are unrelated among paid apps (Spearman -0.06).
- Family, Game and Tools hold 38% of apps, but Education (106 apps) has a median of 1,000,000 installs.
- Rating is unrelated to installs (Spearman 0.03), but small apps have far more extreme ratings.
- Apps updated recently rate higher: 4.27 for updates in the last month vs 4.05 for apps not updated in over 2 years.
- `reviews_per_install` is the strongest signal for rating (Spearman 0.38, against 0.12 for raw reviews), and it holds inside every install tier.

## Engineered features

| Feature | Type | Description |
|---|---|---|
| `update_year` | Date | Year of the last update |
| `days_since_update` | Date | Days between the last update and the snapshot date (2018-08-08) |
| `log_installs` | Math | log10(installs + 1) |
| `log_reviews` | Math | log10(reviews + 1) |
| `reviews_per_install` | Math | Reviews divided by installs, a measure of user engagement |
| `est_min_revenue_usd` | Domain | Price x installs, a lower bound on sales revenue |
| `is_paid` | Encoding | 1 for paid apps, 0 for free |
| `primary_genre` | Categorical | First genre listed |
| `genre_count` | Categorical | Number of genres listed |
| `min_age` | Encoding | Content rating as a minimum age (0, 10, 13, 17, 18) |
| `min_android_version` | Domain | Minimum Android version as a number |
| `size_varies_with_device` | Flag | 1 if the size was "Varies with device" |
| `category_app_count` | Aggregation | Number of apps in the same category |
| `installs_vs_category_median` | Aggregation | Installs relative to the category median |
| `install_tier` | Binning | Low, Medium, High, Very high |
| `size_bucket` | Binning | Small (<10 MB), Medium (10-50 MB), Large (50 MB+) |

When predicting installs, leave out the features built from installs (`log_installs`, `reviews_per_install`, `est_min_revenue_usd`, `installs_vs_category_median`, `install_tier`) to avoid data leakage. None of the features use `rating`.

## Dataset dimensions

| | Rows | Columns |
|---|---|---|
| Original | 10,841 | 13 |
| Final | 9,639 | 28 |

## How to run

The notebook is saved with all outputs, so it can be read on GitHub without running anything. To run it yourself:

1. Install Python 3 and the libraries:

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

2. Clone the repository and open the notebook from the repository folder, so the CSV is found:

```bash
jupyter notebook playstore_eda.ipynb
```

3. Choose **Run All**. The notebook recreates `googleplaystore_cleaned.csv`.

To run it in Google Colab instead, upload `playstore_eda.ipynb` and `googleplaystore.csv`, then choose **Runtime > Run all**.

Tested with pandas 2.2 and 3.0; both give the same cleaned dataset.
