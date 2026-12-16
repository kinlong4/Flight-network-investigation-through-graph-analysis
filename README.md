# Global Flight Network Analysis

A network science and machine learning study of the world’s 50 busiest airports, exploring how airport connectivity relates to passenger traffic.

Completed for the **PC5253 Final Project** at the **National University of Singapore**, April 2024.

## Overview

This project analyses the network of the 50 busiest airports in 2018 and investigates whether passenger numbers and network metrics can predict airport centrality.

The analysis combines:
- **Network analysis:** eccentricity, degree, betweenness, closeness, eigenvector centrality, Katz centrality, PageRank, and clustering coefficient.
- **Network visualisation:** Kamada–Kawai layout and geographical airport mapping.
- **Machine learning:** linear regression to predict degree and betweenness centrality, using 2021 data for training and 2022 data for testing.

## Data

- **OpenFlights:** airport information (2017) and flight routes (2014).
- **Kaggle:** busiest-airport passenger statistics for 2021 and 2022.

## Methodology

1. Construct and visualise the airport network.
2. Identify centre and periphery airports using eccentricity.
3. Compare centrality measures and airport rankings.
4. Train linear regression models using leave-one-out cross-validation.
5. Evaluate predictions on 2022 data using RMSE and R².

## Key Findings

- The analysed network has a **diameter of 3** and a **radius of 2**.
- High passenger traffic does not necessarily imply a central network position.

<img width="1274" height="754" alt="flight_network_analysis" src="flight_network_analysis.png" />

- PageRank was the strongest predictor in the reported feature-ranking analysis; passenger numbers contributed comparatively little.
- On the 2022 test data, degree centrality predictions achieved **R² ≈ 0.851**.

<img width="1274" height="754" alt="flight network prediction" src="Prediction_accuracy.png" />

## Limitations

The study combines datasets from different years and focuses on a small airport sample. Findings describe associations within the analysed network and should not be interpreted as causal relationships or evidence of performance across the entire global aviation network.

## Authors

Song Zichen, Chen Wenli, Guo Meixi, and Wong Kin Long Anson  
Department of Physics, National University of Singapore

## Data Sources

- [OpenFlights](https://openflights.org/data)
- [Kaggle: List of Busiest Airports by Passenger Traffic](https://www.kaggle.com/datasets/rajkumarpandey02/list-of-busiest-airports-by-passenger-traffic)
