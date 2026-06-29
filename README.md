# Market Basket Analysis — IMDB Top 1000

Project for the **Algorithms for massive data** module — Master in Data Science for Economics, Università degli Studi di Milano (a.y. 2025/26).

The task (Project 2) is to find frequent itemsets via market-basket analysis on the
[IMDB Top 1000 Movies and TV Shows](https://www.kaggle.com/datasets/harshitshankhdhar/imdb-dataset-of-top-1000-movies-and-tv-shows)
dataset: each movie is treated as a *basket* and its actors (`Star1`–`Star4`) as *items*, looking for actors that frequently co-star together.

## Contents

- **`MarketBasketAnalysis_imdb.ipynb`** — the Colab notebook with the full implementation (A-Priori with triangular-matrix and triples storage, PCY, Multistage, Multihash, and SON).
- **`report.pdf`** — the report describing the dataset, preprocessing, algorithms, scalability, and experimental results.

## Running the notebook

Open the notebook in Google Colab and insert your own Kaggle API credentials in the
download cell (`KAGGLE_USERNAME` / `KAGGLE_KEY`) to fetch the dataset.

