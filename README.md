# Dataset Description — Video Games Dataset

## ARTI406 - Machine Learning | Assignment 1
**Student:** Zainab Saeed Almaghaslah  
**Student ID:** 2230006830

---

## Overview

This dataset contains sales and metadata for **64,017 video games** across multiple platforms, regions, and genres. It is available on [Kaggle](https://www.kaggle.com/datasets/ujjwalaggarwal402/video-games-dataset) by Ujjwal Aggarwal.

It is well-suited for Exploratory Data Analysis (EDA) and machine learning tasks such as **sales prediction**, **genre classification**, and **regional market analysis**.

---

## Files Included

| File | Description |
|---|---|
| `Video Games Data.csv` | Main dataset with game metadata and sales figures |
| `vg_data_dictionary.csv` | Column descriptions |
| `ARTI406_Assignment1_VideoGames.ipynb` | Jupyter Notebook with full EDA |
| `README.md` | This file |

---

## Column Descriptions

| Column | Type | Description |
|---|---|---|
| `img` | String | URL slug for the game box art image |
| `title` | String | Name of the video game |
| `console` | String | Platform the game was released on (e.g., PS4, PC, XOne) |
| `genre` | String | Game genre (e.g., Action, Sports, RPG) |
| `publisher` | String | Company that published the game |
| `developer` | String | Studio that developed the game |
| `critic_score` | Float | Metacritic review score out of 10 |
| `total_sales` | Float | Global sales in millions of copies |
| `na_sales` | Float | North American sales in millions |
| `jp_sales` | Float | Japanese sales in millions |
| `pal_sales` | Float | European & African sales in millions |
| `other_sales` | Float | Rest-of-world sales in millions |
| `release_date` | Date | Date the game was released (DD-MM-YYYY) |
| `last_update` | Date | Date the entry was last updated |

---

## Dataset Statistics

| Property | Value |
|---|---|
| Total Records | 64,017 |
| Total Columns | 14 |
| Numeric Columns | 6 |
| Categorical Columns | 6 |
| Date Columns | 2 |
| Duplicate Rows | 0 |
| Consoles Covered | 81 |
| Genres | 20 |
| Publishers | 3,383 |

---

## Missing Values Summary

| Column | Missing Count | Missing % |
|---|---|---|
| `img` | 0 | 0% |
| `title` | 0 | 0% |
| `console` | 0 | 0% |
| `genre` | 0 | 0% |
| `publisher` | 0 | 0% |
| `developer` | 17 | ~0.03% |
| `critic_score` | 57,339 | ~89.6% |
| `total_sales` | 45,095 | ~70.4% |
| `na_sales` | 51,380 | ~80.3% |
| `jp_sales` | 57,291 | ~89.5% |
| `pal_sales` | 51,193 | ~79.9% |
| `other_sales` | 48,889 | ~76.4% |
| `release_date` | 7,052 | ~11% |
| `last_update` | 46,138 | ~72.1% |

> **Note:** High missingness in sales and critic score columns is common in this type of scraped dataset — not all games have Metacritic reviews or publicly reported sales figures.

---

## Key Findings from EDA

- **Sales are heavily right-skewed**: Most games sell under 0.5 million copies; a few blockbusters (e.g., GTA V) sell over 20 million
- **Top genre by sales**: Sports, Action and Shooter
- **Largest market**: North America dominates regional sales
- **Peak era**: Game releases and total sales peaked in the mid-2000s to early 2010s
- **Critic score vs Sales**: Weak positive correlation — a high review score does not guarantee commercial success
- **Top platform by game count**: PC (12,617 games)

---

## Potential ML Applications

- Predict `total_sales` using game metadata (regression)
- Classify genre from title/publisher features (classification)
- Recommend games based on similarity of features (clustering)
- Identify factors that make a game commercially successful


---

## Purpose of Using This Dataset

This dataset was chosen for Assignment 1 of ARTI406 - Machine Learning for the following reasons:

1. **Rich and diverse data** — It contains a wide range of features including numeric (sales, critic scores), categorical (genre, console, publisher), and date columns, making it ideal for practicing all EDA techniques
2. **Real-world relevance** — Video game sales data reflects actual market behavior and trends, making the analysis meaningful and interesting to interpret
3. **Challenging missing data** — The high percentage of missing values in sales and critic score columns provides a realistic data cleaning challenge
4. **Multiple analysis angles** — The dataset supports univariate, bivariate, regional, time-based, and correlation analysis all in one place
5. **ML readiness** — After EDA, this dataset can be used to build a machine learning model to predict game sales based on genre, platform, critic score, and release year

---

## Source

- **Kaggle dataset:** [Video Games Dataset](https://www.kaggle.com/datasets/ujjwalaggarwal402/video-games-dataset) by Ujjwal Aggarwal
