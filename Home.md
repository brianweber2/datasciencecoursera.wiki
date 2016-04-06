#Welcome to the datasciencecoursera wiki!

This repository is where I am storing all of my programming assignments from Coursera's Data Science Specialization.

## Introduction to R Programming
### Week 2
The following R scripts are from week 2 of the course Introduction to R Programming.

**_pollutantmean.R_**

This function requires three inputs and returns the mean value of the specified pollutant mean based on the csv files selected:

1. Directory: a string defining the absolute directory or relative to the working directory where the folder "specdata" is located.

2. Pollutant: a string either "sulfate" or "nitrate".

3. id: a numeric vector or range between 1 and 332.


**_complete.R_**

This function requires two inputs and returns the total number of completed cases for the specified index of csv files:

1. Directory: a string defining the absolute directory or relative to the working directory where the folder "specdata" is located.

2. id: a numeric vector or range between 1 and 332.

**_corr.R_**

This function requires two inputs and uses the complete.R function in the code. This function returns a numeric vector of correlations based on the required number of completed cases, or threshold to compute the correlation between nitrate and sulfate.

1. Directory: a string defining the absolute directory or relative to the working directory where the folder "specdata" is located.

2. threshold: threshold is a numeric vector of length 1 indicating the number of completely observed observations (on all variables) required to compute the correlation between nitrate and sulfate; the default is 0.

# Week 3
The following R script is from week 3 of the course Introduction to R Programming.

**_cachematrix.R_**

This script has two functions. They are described in detail below.

1. makeCacheMatrix: this function creates a special "matrix", which is really a matrix containing a function to:

* set the value of the matrix
* get the value of the matrix
* set the value of the inverse matrix
* get the value of the inverse matrix

2. cacheSolve: this function solves for the inverse of the special "matrix" created with the above function.