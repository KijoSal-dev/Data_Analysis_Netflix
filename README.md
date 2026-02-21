Data Analysis Netflix Project

# Overview
This project performs an exploratory data analysis (EDA) on a Netflix dataset to uncover insights about content types, durations, and key contributors such as directors, actors, and countries. The goal is to better understand the composition and characteristics of Netflix’s content library.

## 🚀 Brief Approach Summary
1. Cleaned and preprocessed the dataset by handling missing values and standardizing inconsistent formats.
2. Converted mixed duration formats into numerical values for accurate analysis.
3. Split and expanded multi-value columns (directors, cast, countries) for proper aggregation.
4. Performed EDA and created visualizations to identify trends in content distribution, top contributors, and movie durations.

# Dataset & Preprocessing
The original dataset contained missing values and inconsistent formatting across several columns. To prepare the data for analysis, the following preprocessing steps were applied:
1. Handling Missing Values:
- Rows with missing date_added values were removed.
- Missing values in the director, cast, country, rating, and duration columns were filled with placeholders such as None Specified, Not Listed, or Not Specified to preserve dataset integrity.

2. Data Type Standardization:
The duration column included mixed formats (e.g., 90 min, 2 Seasons).
Text such as min, Season, and Seasons was stripped, and the column was converted to an integer format to enable numerical analysis.

3. Data Cleaning:
Leading and trailing whitespaces were removed from string fields to avoid duplicate categorical entries.
Multi-value fields (e.g., directors, cast, and countries) were split and expanded for accurate aggregation and analysis.

# Analysis & Visualizations
Key insights were extracted and visualized using charts and statistical summaries:
1. Content Distribution:
Movies dominate Netflix’s catalog, accounting for 69.7% of the content, while TV Shows make up 30.3%.
2. Top Directors:
After separating multiple director entries and excluding unspecified values, Rajiv Chilaka emerged as the most prolific director with 22 movies, followed by Raúl Campos and Jan Suter.
3. Movie Duration Analysis:
Most movies fall within the 90–120 minute range, with a median duration of approximately 100–110 minutes.
The distribution is right-skewed, indicating the presence of longer films as outliers.
4. Top Movie Producing Countries:
The United States leads in movie production, followed by India, highlighting the primary geographical contributors to Netflix’s movie catalog.
5. Top Movie Actors:
Despite a large number of missing cast entries, the analysis identified Anupam Kher, Rupa Bhimani, and Om Puri among the most frequently appearing actors.

# Project Outcomes
This analysis provides a clear and structured overview of Netflix’s content library:
- Quantitative comparison of Movies vs. TV Shows
- Identification of leading directors, actors, and producing countries
- Insights into typical movie durations
- Actionable findings that can inform content strategy, acquisition decisions, and production planning

# Challenges Faced
Several challenges were addressed during the project:
- Extensive Missing Data in key columns such as director, cast, and country
- Inconsistent Duration Formats, requiring careful string manipulation
- Multi-value Cells, necessitating splitting and stacking operations
- Inconsistent Text Entries, resolved through additional cleaning steps

# Conclusion

The insights gained from this project establish a strong foundation for further analysis, including trend analysis over time, genre-specific exploration, or comparisons with other streaming platforms. The cleaned and structured dataset is now well-suited for advanced analytics, modeling, or reporting.
