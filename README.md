# NYC Yellow Taxi Big Data ML Project

This project applies machine learning to NYC Yellow Taxi trip records from 2022 and 2023. The data comes from the NYC Taxi and Limousine Commission and is processed through a medallion architecture in Databricks using PySpark. Four machine learning algorithms are applied to classify and cluster trip behaviour at scale.

## Why Yellow Taxi and Not a Different Dataset

The module labs used Yellow Taxi data, but only a narrow slice of it, typically a single month or a small sample from a single year. This project uses the full 2022 and 2023 records, which together span 24 monthly parquet files and over 77 million rows. That is a fundamentally different scale and scope.

Beyond size, the methodology here is also completely different. The labs used basic standalone scripts with no pipeline structure. This project builds a proper Bronze, Silver and Gold medallion architecture in Databricks, implements PySpark MLlib pipelines with StringIndexer, VectorAssembler and StandardScaler stages, applies CrossValidator for hyperparameter tuning and evaluates models with multiple metrics. None of that appeared in the lab exercises.

The research questions are also distinct. The labs demonstrated how algorithms work on a small sample. This project asks whether trip cost can be predicted at scale, how trips cluster by distance and spend behaviour, and how model performance holds across a full two year dataset with over 19 features. These are different problems with different engineering requirements.

Using the same data source does not mean using the same dataset. The years covered, the volume of data, the pipeline design and the questions being asked are all independent of what the labs touched.

## Dataset

Source: NYC TLC Yellow Taxi Trip Records, available at https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page

Years: 2022 and 2023

Total records: over 77 million trips

Features: 19 columns including vendor ID, pickup and dropoff timestamps, passenger count, trip distance, rate code, pickup and dropoff location IDs, payment type, fare amount, tip amount, tolls, surcharges and total amount

Format: Parquet, partitioned by month

The dataset satisfies the assignment requirement of being larger than 1GB and having more than 10 features.

## Architecture

The project uses a three layer medallion pipeline.

Bronze layer: all 24 monthly parquet files are loaded and merged with schema standardisation. Row count is validated at ingestion.

Silver layer: data is cleaned, invalid rows are dropped, datetime features are extracted and a binary label called isexpensive is created for classification. A 10 percent sample is written out for model development.

Gold layer: aggregated trip statistics by location, hour, day and payment type are exported for Tableau visualisation.

## Machine Learning Algorithms

KMeans Clustering via PySpark MLlib. Groups trips into three clusters based on distance, passenger count, tip amount and total amount. Evaluated using silhouette score.

Logistic Regression via PySpark MLlib. Classifies whether a trip is expensive based on trip features. Evaluated using AUC, accuracy, precision, recall and F1.

Random Forest Classifier via PySpark MLlib. Same classification task as logistic regression. Compared directly to provide a performance benchmark.

A scikit-learn baseline is included for single node comparison against the distributed MLlib implementations.

## Repository Structure

Bronze-Tabl.ipynb handles data ingestion and the bronze layer write.

K-Means-1.ipynb contains the KMeans clustering pipeline and evaluation.

Logistic-Regression.ipynb contains the logistic regression pipeline and metrics.

Random-Forest-1.ipynb contains the random forest pipeline and metrics.

## Tools and Environment

Databricks on Azure was used for all distributed processing. PySpark and MLlib handled the pipeline and modelling. Tableau Public was used for visualisation of the gold layer export.

## Results Summary

All results are taken directly from notebook outputs and are not estimated.

Logistic Regression AUC: 0.9991, Accuracy: 0.9862

Random Forest AUC: 0.9976, Accuracy: 0.9776

KMeans Silhouette Score: 0.7953

KMeans identified three distinct clusters. Cluster 0 represents short low cost trips, Cluster 1 represents long high value trips and Cluster 2 represents very long premium trips.

## Data Source and Licensing

The NYC TLC trip record data is published under a public domain licence and is freely available for research and educational use.
