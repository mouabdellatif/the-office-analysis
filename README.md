# The Office: Popularity, Quality, and Guest Appearances

Exploratory data analysis in Python of every episode of *The Office* (US) to see how viewership and ratings changed over the series, and whether episodes with guest stars stood out.

> Based on a DataCamp guided project. The analysis and code are mine.

## Overview
- **Goal:** Understand how the popularity (viewership) and quality (IMDb rating) of the show varied across episodes, and how guest appearances relate to both.
- **Dataset:** `office_episodes.csv`, 188 episodes across 9 seasons (2005-2013), 14 columns including season, rating, votes, viewership (millions), duration, director, writers, guest stars, and a scaled rating (0-1). Source: [The Office dataset on Kaggle](https://www.kaggle.com/nehaprabhavalkar/the-office-dataset).
- **Tools:** Python, pandas, Matplotlib, Jupyter Notebook

## Process
1. **Loaded and inspected** the dataset with pandas.
2. **Encoded quality as color:** looped over the episodes and assigned a color from the scaled rating: red (below 0.25), orange (0.25-0.5), light green (0.5-0.75), dark green (0.75 and above).
3. **Encoded guest appearances as size:** larger markers for episodes with guest stars (250) and smaller markers for those without (25).
4. **Built a scatter plot** of episode number vs. viewership (millions), combining viewership, rating, and guest appearances in one chart.
5. **Identified the most-watched episode** and extracted its guest stars.

## Key Findings
- The dataset covers **188 episodes**, and **29 of them have guest stars**.
- The **most-watched episode is "Stress Relief" (Season 5)** with about **22.9 million viewers**, far above every other episode (the next highest is about 11.2 million). It was also highly rated (9.7) and featured guest stars Cloris Leachman, Jack Black, and Jessica Alba.
- The chart shows viewership holding strong through the middle seasons and declining in the later ones.

## Visuals
<!-- Save the chart from the notebook into images/ and update the file name -->
![Popularity, quality, and guest appearances](images/office_scatter.png)

## How to Run
```bash
pip install pandas matplotlib jupyter
jupyter notebook notebook.ipynb
```
The notebook reads the data from `datasets/office_episodes.csv`.

## Repository Structure
```
├── notebook.ipynb            # main analysis
├── datasets/
│   └── office_episodes.csv   # dataset
├── images/                   # exported chart
└── README.md
```

## Possible Next Steps
- Compare average viewership and ratings for episodes with and without guest stars.
- Plot average viewership and rating per season.
- Explore whether directors or writers are linked to higher-rated episodes.
