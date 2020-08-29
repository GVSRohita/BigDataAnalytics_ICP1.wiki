# Big Data Analytics and Applications - ICP1

### ROHITA GOPARAJU

## Reading the data from Google Drive:
I have uploaded the data given with the problem statement in google drive and read the data by mounting the drive in the google collab.

![Screen Shot 2020-08-28 at 10 51 16 PM](https://user-images.githubusercontent.com/22124420/91628417-25a95d00-e985-11ea-8867-90397708ae24.png)

## Data Cleaning:
After reading the data, I analyzed the data info in order to clean the unnecessary data. I dropped the unnecessary columns which will not be useful in the analysis part.
![Screen Shot 2020-08-28 at 10 51 34 PM](https://user-images.githubusercontent.com/22124420/91628352-7076a500-e984-11ea-8d86-b4618b2a8fcc.png)

![Screen Shot 2020-08-28 at 10 51 54 PM](https://user-images.githubusercontent.com/22124420/91628354-71a7d200-e984-11ea-9fc4-6cd67a529ade.png)

## Data Analysis Tasks:

* **Descriptive Statistical Analysis - Mean, Median, Mode**
In this part of the analysis, I found out the mean(average value), median(center value) and mode(most occurred value) of the column perimeter_se in the given dataset.

![Screen Shot 2020-08-28 at 10 52 25 PM](https://user-images.githubusercontent.com/22124420/91628418-26da8a00-e985-11ea-9f95-4b2cc54264ce.png)

_Observation:_ There is more than one most occurred value for the selected column

* **Exploratory Data Analysis**
This part includes finding the relation between any two columns in the given dataset.

![Screen Shot 2020-08-28 at 10 53 05 PM](https://user-images.githubusercontent.com/22124420/91628420-27732080-e985-11ea-9833-e8fda7328a00.png)

![Screen Shot 2020-08-28 at 10 53 23 PM](https://user-images.githubusercontent.com/22124420/91628421-280bb700-e985-11ea-876b-01fd44f758ea.png)

_Observation:_ It seems that there is a close relationship between the column fractal_dimension_se and smoothness_mean, but not much between radius_mean and texture_mean.

* **Correlation**
Here I made a heat map which shows the correlation between the columns with each other in the data.

![Screen Shot 2020-08-28 at 10 53 40 PM](https://user-images.githubusercontent.com/22124420/91628355-72406880-e984-11ea-86be-4f76b35015cb.png)

![Screen Shot 2020-08-28 at 10 54 48 PM](https://user-images.githubusercontent.com/22124420/91628356-72d8ff00-e984-11ea-886e-b493aef79f95.png)

_Observation:_ The texture_mean column closely relates with texture_worst, compactness_worst, area_worst among others.

* **Creating Github repo:**
Finally I created the github repository and imported all the code from google collab to the repository:

![Screen Shot 2020-08-28 at 10 50 28 PM](https://user-images.githubusercontent.com/22124420/91628350-6f457800-e984-11ea-9488-0f208de7bf8e.png)

## Learnings:
I have closely learned the various types of analysis that can be performed on the given data set and how it is done at the basic level.