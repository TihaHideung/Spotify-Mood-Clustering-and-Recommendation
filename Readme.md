# Spotify Mood Clustering and Recommendation

A machine learning project that clusters Spotify songs based on their audio features and generates mood based music recommendations using the K-Means clustering algorithm.

## Overview

This project aims to classify songs into mood clusters using Spotify audio features and recommend songs that best match the selected mood. The clustering process is evaluated using multiple clustering metrics and validated with the MuSe (Music Sentiment) dataset. :contentReference[oaicite:0]{index=0} :contentReference[oaicite:1]{index=1}

## Features

- Data preprocessing and cleaning
- Exploratory Data Analysis (EDA)
- Feature normalization
- K-Means clustering
- Elbow Method and Silhouette Score for optimal cluster selection
- Cluster evaluation
- Mood-based music recommendation using Euclidean distance
- Validation using the MuSe dataset

## Dataset

This project uses two public datasets:

1. **Spotify Tracks Dataset**
   - Source: Kaggle
   - Contains Spotify song metadata and audio features.

2. **MuSe (Music Sentiment) Dataset**
   - Source: Zenodo
   - Used to validate the generated mood clusters. :contentReference[oaicite:2]{index=2}

## Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## Methodology

- Data preprocessing
- Feature selection
- Data normalization
- K-Means clustering
- Cluster evaluation using:
  - Silhouette Score
  - Davies-Bouldin Index
  - Calinski-Harabasz Index
- Mood validation using the MuSe dataset
- Mood-based music recommendation :contentReference[oaicite:3]{index=3} :contentReference[oaicite:4]{index=4}

## Results

The optimal number of clusters was determined using the Elbow Method and Silhouette Score. The final model identified two mood clusters:

- Happy
- Sad

The clustering performance achieved:

| Metric                  |    Score |
| ----------------------- | -------: |
| Silhouette Score        |   0.4199 |
| Davies-Bouldin Index    |   0.9830 |
| Calinski-Harabasz Index | 92842.99 |

The recommendation system generates songs closest to the centroid of the selected mood using Euclidean distance. :contentReference[oaicite:5]{index=5}
