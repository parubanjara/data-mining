# Data Mining Project - December 8, 2024


## Analysing the Association between Cancers and Socioeconomic Conditions in Metropolitan Statistical Areas Using the Area Deprivation Index


## Introduction

This project aims to explore the relationship between various types of cancers and Area Deprivation
Index (ADI) in Metropolitan Statistical Areas (MSA) or cities in the USA. I analyze the patterns to see whether areas with high ADI have high cancer frequency. While not all cancers may be related to
environment and socioeconomic conditions, it might be reasonable to think that poor quality of life (high
ADI) can be associated with higher risks for cancer of various sites. I hypothesize that cancers that are related to environment and socioeconomic conditions may be explained by the Area Deprivation Index. In this study, I try to uncover the association between various cancers with ADI in MSA and the systemic relationship between a cancer site (organ or system) with another cancer site.

Research questions:

1. Does MSA cluster based on their cancer site rates?
2. Are all cancers in MSA related to socioeconomic factors? Are there cancers that are very
   different from each other?
3. What is the likelihood of cancer in different MSA based on the mean ADI?
4. Is there a correlation of cancer with other cancers and between mean ADI and cancers?


## Data and Methods

Sources:

### United States and Puerto Rico Cancer Statistics from CDC website
`https://wonder.cdc.gov/cancer-v2021.html`
### ADI Dataset from the Neighborhood Atlas website
`https://www.neighborhoodatlas.medicine.wisc.edu/`
### Geospatial Datasets from the US Census Bureau website
`https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-geodatabase-file.2020.html#list-tab-1258746043`


A cluster analysis using KMeans clustering method uncovered how cancers cluster together across all cities.

A correlation analysis showed the relationship between different cancers and ADI in cities based on their cancer rates.

Principal component analysis (PCA) identified how the frequencies of cancers represented across various cities with similar ADI.

Topic modeling using Singular Value Decomposition (SVD) method demonstrated a unique way of evaluating the relationship between various cancer types.
