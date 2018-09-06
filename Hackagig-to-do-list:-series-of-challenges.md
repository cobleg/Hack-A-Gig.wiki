# Introduction
This section provides a list of tasks to deliver a predictive algorithm that accurately forecasts demand for small groups of electricity consumers and individuals. Additional credit will be awarded for methods that could feed into advisory applications to warn customers about high bill moments, giving them insight into the underlying causes of fluctuations in their electricity consumption.

* Providing code for each task is essential to be considered for the next stage of this project.
* Place your code under each task description.
* Post the code on Github and provide a link to me. Extra credit given for sharing with others to help get them over basic code-related challenges.

# Task list
## Download data
* Script for downloading the data from: https://www.kaggle.com/jeanmidev/smart-meters-in-london
* Read the data into a data analysis application (e.g. Python/Anaconda, R, SAS, Weka)
* Link time-series energy data with structural data
## Prepare data for exploratory analysis
* Link data files to facilitate exploration of relationships between variables.
* Identify and flag missing values, outliers.
* Create time index, binary variables for the time of day, week and year.
* create a tidy data set (for infomration see: https://vita.had.co.nz/papers/tidy-data.pdf)
## Explore the data
* Create a table of summary statistics (i.e. min, mean, median, max, std. dev., range, the coefficient of variation) for both the time-series and structural variables.
* Create line plots for time-series data over the following intervals: 24 hours of the day; days of the week; months of the year.
* Create scatter plots of temperature, wind etc. versus electricity consumption.
* Create other visualisations of the data to understand the impact of consumer segmentation on electricity consumption.
* Create clustering visualisation to show interesting patterns in the data.
* Apply any unsupervised learning methods to better understand the patterns in the data.
## Prepare the data for use in deep learning neural networks
* Establish train, test and validate data sets.
* Structure data to feed into MLPs, CNNs etc.
## Establish a test harness
For information, see this article: https://machinelearningmastery.com/create-algorithm-test-harness-scratch-python/
## Apply candidate models
* Create a list of candidate predictive algorithms
* Apply algorithms in test harness.
## Assess performance
* Select and define the appropriate loss functions
## Make a recommendation
* Write a short summary outlining the reasons for recommending a particular algorithm in terms of: ease of application; accuracy; ability to audit the model; reliability; and degree of insight the model generates.