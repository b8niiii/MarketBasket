# Market Basket Analysis — IMDb Top 1000

Project for the **Algorithms for Massive Data** course in the MSc in Data Science for Economics at Università degli Studi di Milano (2025/26).

The project treats each movie in the [IMDb Top 1000 Movies and TV Shows dataset](https://www.kaggle.com/datasets/harshitshankhdhar/imdb-dataset-of-top-1000-movies-and-tv-shows) as a basket and its four leading actors as items. The goal is to identify frequent co-starring patterns and compare scalable frequent-itemset algorithms.

## Implemented algorithms

- Apriori with triangular-matrix storage
- PCY
- Multistage
- Multihash
- SON
- Frequent triples

## Contents

- [MarketBasketAnalysis_imdb.ipynb](MarketBasketAnalysis_imdb.ipynb) — preprocessing, implementation and experiments
- [report.pdf](sn-article-template/report.pdf) — methodology, scalability discussion and results
- [report.tex](sn-article-template/report.tex) — report source

## Run in Google Colab

1. Open the notebook in Colab.
2. Provide Kaggle credentials through Colab secrets or environment variables.
3. Run the cells in order to download the dataset and reproduce the analysis.

The notebook expects `KAGGLE_USERNAME` and `KAGGLE_KEY`. Never commit real credentials.

## Reproducibility notes

The dataset is downloaded from Kaggle rather than committed to this repository. Algorithm parameters and experiment settings are documented in the notebook and report. Results can vary with changes to the upstream dataset or execution environment.

## Academic context

This repository contains a course project. The emphasis is on implementing and comparing algorithms for frequent-itemset mining rather than providing a production recommendation system.
