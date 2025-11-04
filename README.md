# Movies and Shows Analysis Project

## Overview
This project analyzes data from the entertainment industry, focusing on the "Golden Age" of television, which began in 1999 with the release of *The Sopranos*. The primary goal is to investigate the relationship between the number of votes a TV show receives and its IMDb ratings.

## Hypothesis
The main assumption tested in this project is that highly-rated shows released during the "Golden Age" of television (1999 onwards) also have the most votes on IMDb.

## Project Structure
```
.
├── Project 1 - Basic Python Project.ipynb  # Main analysis notebook
└── data/
    └── movies_and_shows (1).csv           # Dataset containing movies and shows information
```

## Stages of Analysis

### 1. Data Overview
- Initial exploration of the dataset
- Understanding the data structure and columns
- Identifying potential data quality issues

### 2. Data Preprocessing
The following data cleaning steps were performed:
- Corrected column header formatting
- Handled missing values
- Removed duplicate entries
- Standardized show type categories
- Fixed formatting inconsistencies

### 3. Data Analysis
The analysis focused on:
- Filtering shows released from 1999 onwards
- Grouping scores into buckets (1-10)
- Identifying and handling outliers
- Calculating average votes per score
- Analyzing the relationship between ratings and number of votes

## Key Findings
The analysis confirmed the initial hypothesis:
- Shows with the top 3 scores (7-9) received the highest number of votes
- The data studied represents approximately 94% of the original dataset
- A clear correlation exists between high ratings and high vote counts

## Technologies Used
- Python
- Pandas for data manipulation and analysis
- Jupyter Notebook for interactive development

## Getting Started
1. Clone this repository
2. Install required dependencies
3. Open `Project 1 - Basic Python Project.ipynb` in Jupyter Notebook
4. Run the cells to reproduce the analysis

## Data Description
The dataset includes the following columns:
- name: Actor/director's name
- character: Character played (for actors)
- role: Person's contribution (actor/director)
- title: Title of the movie/show
- type: Show or movie
- release_year: Year of release
- genres: List of genres
- imdb_score: Score on IMDb
- imdb_votes: Number of votes on IMDb