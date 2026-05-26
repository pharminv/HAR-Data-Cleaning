# Code Book
## Data Source
Data comes from accelerometer and gyroscope sensors of Samsung Galaxy S for human activity recognition.

## Raw Data Overview
- subject: ID of volunteers (1 to 30)
- activity: Six daily activities: WALKING, WALKING_UPSTAIRS, WALKING_DOWNSTAIRS, SITTING, STANDING, LAYING
- Sensor features: Time and frequency domain measurements of body movement.

## Data Transformation
1. Merged training set and test set into one dataset.
2. Retained only columns containing mean() and std().
3. Replaced numeric activity codes with readable activity names.
4. Calculated the mean value of each measurement for every subject and each activity.

## Final Dataset Variables
- subject: Volunteer ID
- activity: Activity name
- Remaining columns: Averaged sensor mean and standard deviation values
