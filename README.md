# Analysis of the Mussels Dataset

This repository contains the statistical analysis of the `Mussels` dataset, based on the study *Distribution of freshwater mussels: coastal rivers as biogeographic islands* (1974) by J.J. Sepkoski, Jr. and Michael A. Rex.

## Overview
The primary objective of this study is to evaluate the factors influencing the distribution and species richness of freshwater mussels across 44 rivers along the eastern coast of the United States (ranging from the St. Lawrence Bay to Alabama).

## Dataset Variables
The dataset includes the following variables:
* `Species`: Total number of mussel species per river.
* `Area` / `ln(Area)`: Drainage area in square miles and its natural logarithm.
* `Stepping Stones to AC/AP/SV/SL`: Distance metrics from major river systems (Alabama-Coosa, Apalachicola, Savannah, St. Lawrence).
* `Nitrate`: Concentration of nitrates ($NO_3$) in ppm.
* `Solid Residue`: Concentration of solid residue (minerals and trace elements).
* `Hydronium`: Concentration of hydronium ions, a key proxy for pH levels.

## Statistical Modeling and Findings
To estimate species richness, we compared a Multiple Linear Regression model with a Generalized Linear Model (GLM) using a Poisson distribution.

- **Best Fit:** The Poisson model with the canonical link function provided the best performance based on the Akaike Information Criterion (AIC).
- **Key Determinants:** Significant predictors include the log-transformed drainage area, proximity to the Apalachicola River, solid residue concentration, and hydronium levels.
- **Ecological Insights:** Results indicate that lower concentrations of hydronium and solid residue, combined with greater proximity to the Apalachicola river, significantly favor higher mussel biodiversity.

## Repository Contents
* `relazione.pdf`: Final report detailing exploratory data analysis, theoretical model validation, and interpretation of results.
* `report.Rmd`: R Markdown source code used for data ingestion, advanced visualizations (violin plots, LOESS curves), and model estimation.

## Authors
Academic project for the Bachelor’s Degree in *Statistics for Technologies and Sciences* at the University of Padua.

* Leonardo Perin
* Stefano Terrone
