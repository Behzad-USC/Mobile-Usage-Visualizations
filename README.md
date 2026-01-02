## Overview
This project focuses on reading, analyzing, and visualizing mobile usage data stored in a SQLite database. 
The workflow is divided into data ingestion and exploratory data visualization. Using Python libraries such as Pandas, SQLite, Matplotlib, and Seaborn, the project extracts structured user data and generates a series of informative visualizations to uncover patterns in mobile device usage behavior.

## Academic Context
This project was completed as part of DSCI 510 – Principles of Programming for Data Science at the University of Southern California. The assignment specification and starter code were provided by the course instructor. All implementation and logic are my own.

## Files
Mobile-Usage-Visualizations.ipynb: Contains implementations of all required functions

## Implementations
- Function 1: Reading the Data: <br>
This function reads the data from the provided mobile usage.db SQLite database and loads the data from the user data table into a Pandas DataFrame. 
- Function 2: Creating and Saving Visualizations: <br>
This function Using the data loaded in function 1, writes the code that will create the following visualizations and save them as files in the specified formats inside a directory named results.
- Function 3: Creating a heatmap showing the correlation between the following columns: <br>
Screen On Time (hours/day), Number of Apps Installed, Data Usage (MB/day), App Usage Time (min/day), and User Behavior Class.


