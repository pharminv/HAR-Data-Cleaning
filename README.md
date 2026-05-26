# Human Activity Recognition Data Cleaning Project
This project cleans sensor data collected from Samsung Galaxy S smartphones and generates a tidy dataset.

## Files
- run_analysis.R: Main R script for data merging, filtering, renaming and aggregation
- CodeBook.md: Explanation of variables and data processing steps
- tidy_data.txt: Final tidy dataset

## How to run
1. Place the folder "UCI HAR Dataset" in your Downloads folder.
2. Run run_analysis.R in R.
3. The output file tidy_data.txt will be created automatically.

## Processing Steps
1. Combine training and test datasets.
2. Extract columns for mean and standard deviation measurements.
3. Use descriptive names for activities.
4. Rename variables clearly.
5. Calculate average values for each variable grouped by subject and activity.
