# Analyzing Students' Mental Health 🧠

![Mental Health Banner](mentalhealth.jpg)

## Project Overview
Does going to university in a different country affect your mental health? 

In 2018, a Japanese international university surveyed its students and published a study revealing that international students face a higher risk of mental health difficulties than the general population. The study highlighted that **social connectedness** (belonging to a social group) and **acculturative stress** (stress associated with joining a new culture) are highly predictive of depression.

In this project, I used **SQL** within a Jupyter Notebook environment to explore this dataset and determine how the length of a student's stay impacts their overall mental health and stress levels.

## Repository Contents
* **`notebook.ipynb`**: The main Jupyter Notebook containing the SQL queries and data analysis.
* **`students.csv`**: The raw dataset containing survey results from the students.
* **`mentalhealth.jpg`**: Header image for the project.

## The Dataset
The dataset (`students.csv`) contains the following key metrics:
* `inter_dom`: Student type (International or Domestic)
* `stay`: Current length of stay in years
* `todep`: Total score of depression (PHQ-9 test)
* `tosc`: Total score of social connectedness (SCS test)
* `toas`: Total score of acculturative stress (ASISS test)

## Key Questions Answered
1. How do average depression (PHQ-9), social connectedness (SCS), and acculturative stress (ASISS) scores differ among international students based on their length of stay?
2. Are longer lengths of stay associated with better or worse mental health outcomes?

## Tools & Technologies
* **Language/Environment:** SQL, Jupyter Notebook
* **Techniques Used:** Data Aggregation (`COUNT`, `AVG`), Rounding (`ROUND`), Grouping (`GROUP BY`), Filtering (`WHERE`), and Sorting (`ORDER BY`).

## How to View This Project
To view the analysis, simply click on the `notebook.ipynb` file in this repository. GitHub will render the notebook automatically, allowing you to see the SQL code and the resulting data tables side-by-side.
