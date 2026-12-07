# Netflix Data Analysis

An exploratory data analysis of Netflix's catalogue using Python, looking at what content Netflix offers, where it comes from and how its strategy has changed over time.


## Table of Contents

1. [Project Overview](#project-overview)
2. [Data Cleaning](#data-cleaning)
3. [Analysis Scope](#analysis-scope)
4. [Exploratory Data Analysis](#exploratory-data-analysis)
5. [Key Findings](#key-findings)
6. [Recommendations](#recommendations)
7. [Limitations](#limitations)
8. [References](#references)


## Project Overview

Netflix's catalogue has grown and changed a lot over the years. This project cleans and explores a dataset of Netflix titles to understand the mix of content on the platform, the countries it comes from, who it is aimed at and when it was added.

**Dataset:** Netflix titles dataset from Kaggle, 7,789 rows and 11 columns (`show_id`, `category`, `title`, `director`, `cast`, `country`, `release_date`, `rating`, `duration`, `type`, `description`).

**Tools:** 
- Python: Pandas, Matplotlib, Seaborn
- Jupyter Notebook

**Files in this repository**
- `Python Netflix Data Project.ipynb` - full analysis with code, outputs and charts
- `Netflix Dataset.csv` - raw data



## Data Cleaning


| Issue | Action taken |
|---|---|
| 2 exact duplicate rows | Removed, leaving 7,787 rows |
| Missing `director`, `cast` and `country` | Filled with "Unknown" so the rows are kept |
| Missing `rating` values | Labelled "Not Rated" |
| `release_date` stored as text, and it holds the date the title was **added** to Netflix | Converted to a date column named `date_added`; extracted `year_added` and `month_added`. 10 rows have no usable date and were left empty |
| `duration` mixes minutes (movies) and seasons (TV shows) | Split into two numeric columns: `duration_min` and `seasons` |
| 14 different ratings are hard to read | Grouped into 5 audience categories: Kids, Older Kids, Teens, Adults, Not Rated |
| `country`, `type` (genres) and `director` hold multiple values per cell | Split into one row per value before counting |


## Analysis Scope

The analysis answers eight questions:

1. What is the split between Movies and TV Shows?
2. How has the amount of content added changed over time?
3. Which countries produce the most content?
4. Who is the content aimed at?
5. Which genres are the most common?
6. How long are movies, and how many seasons do TV shows have?
7. Is there a pattern in when titles are added?
8. Which directors have the most titles?

The yearly trend covers 2012-2020 only because 2021 is incomplete.


## Exploratory Data Analysis

### Movies vs TV Shows
<img width="820" height="706" alt="1_movies_vs_shows" src="https://github.com/user-attachments/assets/492be317-a48a-4b2e-9b1f-983996dcbe98" />


### Content added per year
<img width="820" height="706" alt="2_content_per_year" src="https://github.com/user-attachments/assets/ff568d3d-cf31-4a30-9ee6-b98912d02f21" />


### Top 10 countries
<img width="820" height="706" alt="3_top_countries" src="https://github.com/user-attachments/assets/a035dbc3-4210-4e40-afe4-423b88023f68" />


### Target audience
<img width="820" height="706" alt="4_audiences" src="https://github.com/user-attachments/assets/9a0512dc-96a7-4869-9eb7-827023a259bf" />


### Top 10 genres
<img width="820" height="706" alt="5_top_genres" src="https://github.com/user-attachments/assets/b45d08ca-19d9-4cd3-ae74-93defff94850" />


### Movie length and seasons per show
<img width="820" height="706" alt="6_duration" src="https://github.com/user-attachments/assets/5f9cbe21-0168-422f-90e8-4e0af463287d" />


### Titles added by month
<img width="820" height="706" alt="7_monthly" src="https://github.com/user-attachments/assets/c12ac8b9-22c2-47b3-b003-a51094853a99" />

### Top Directors
<img width="820" height="429" alt="8_top_directors" src="https://github.com/user-attachments/assets/7a4d9137-99ee-4dfe-81c5-720c6bd3918d" />



## Key Findings

1. **Movies dominate the catalogue:** About 69% of titles are movies and 31% are TV shows.
2. **Rapid growth, then a slowdown:** Titles added per year grew from 443 in 2016 to 2,153 in 2019 (roughly 5x). In 2020, movie additions fell about 12% while TV show additions rose about 6%.
3. **The US leads, India is second:** The United States has about 3,300 titles, followed by India (990), the UK (722) and Canada (412).
4. **Mostly adult and teen content:** Around 45% of titles are rated for adults and 30% for teens. Kids' content is about 10%.
5. **Most common genres:** International Movies (2,437), Dramas (2,106) and Comedies (1,471).
6. **Length:** the median movie is 98 minutes, and about two thirds of TV shows have only one season.
7. **Seasonality:** December (833), October (785) and January (757) are the busiest months for additions. February (472) is the quietest.
8. **Directors:** The most frequent director has only 21 titles, so the catalogue is spread across many creators.


## Recommendations

These are suggestions based only on the catalogue data in this project:

- **Keep investing in TV series.** Movie additions fell in 2020 while TV additions kept growing, and most shows have a single season, so there may be room for more multi-season series.
- **Keep growing international content.** India, South Korea, Japan and Spain all appear in the top countries, and International Movies is the top genre.
- **Look at the kids' and family catalogue.** Only about 10% of titles are aimed at kids, which may be a gap worth checking against viewing data.
- **Plan releases around the busy months.** Additions cluster at the end and start of the year, so marketing could be timed to match.


## Limitations

- The dataset has **no viewership or popularity data**, so it describes what is in the catalogue, not what people watch.
- The data ends in early 2021, so 2021 is incomplete and newer trends are not captured.
- About 31% of titles have no director listed, so director findings only cover titles where it is known.
- `release_date` is the date added to Netflix, not the year the title was made.


## References

- [Netflix titles dataset](https://drive.google.com/file/d/1onnnjpo8ZHiI_aJ_2yxXwu32ZilC9s1M/view)
- [Pandas documentation](https://pandas.pydata.org/docs/)
- [Matplotlib documentation](https://matplotlib.org/stable/)
- [Seaborn documentation](https://seaborn.pydata.org/)
