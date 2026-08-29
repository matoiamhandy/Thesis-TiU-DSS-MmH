Spatio-Temporal Housing Price Forecasting

This repository contains the code and data used for my Master’s thesis in Data Science and Society at Tilburg University.

The thesis investigates whether explicitly modelling spatial relationships between local housing markets improves ZIP-code-level housing price forecasts. It compares several spatio-temporal Graph Neural Network (GNN) architectures with a gradient-boosted tree baseline using housing market data for the Los Angeles metropolitan area.

Models

Four forecasting approaches are evaluated:

* LightGBM – gradient-boosted tree model using engineered temporal and spatial lag features
* STGCN – Spatio-Temporal Graph Convolutional Network
* Graph WaveNet – spatio-temporal model combining dilated temporal convolutions with adaptive graph learning
* AGCRN – Adaptive Graph Convolutional Recurrent Network

Different representations of spatial relationships between ZIP codes are evaluated, including Queen contiguity and k-nearest-neighbour graphs.

Data

The analysis is based primarily on the HouseTS dataset, which combines monthly housing market indicators with demographic, socioeconomic and point-of-interest variables.

Additional macroeconomic variables, including mortgage rates and inflation, are incorporated into the forecasting dataset.

The repository includes the processed Los Angeles subset and the spatial data required to construct the ZIP-code network.

Repository Contents

The main modelling notebooks are:

* LightGBM_LA_sweep_final.ipynb – LightGBM training and hyperparameter evaluation
* STGCN_LA_sweep_final.ipynb – STGCN experiments
* GraphWaveNet_LA_EA_sweep_final.ipynb – Graph WaveNet with adaptive adjacency
* GraphWaveNet_LA_FA_sweep_final.ipynb – Graph WaveNet with fixed adjacency
* AGCRN_LA_sweep_final.ipynb – AGCRN experiments
* model_comparison.ipynb – comparison and analysis of model performance

Processed datasets and supporting files required by the notebooks are also included.

Results

LightGBM achieved the highest overall forecasting accuracy, while AGCRN was the strongest-performing GNN.

The results indicate that, for this dataset, temporal and macroeconomic information provides substantial predictive value, while explicitly modelling spatial network structure provides a smaller improvement than initially expected.

Dependencies

The project was developed in Python and relies on the following main libraries:

Data Processing

* numpy
* pandas

Spatial Analysis

* geopandas
* shapely
* libpysal
* esda

Machine Learning

* scikit-learn
* lightgbm

Deep Learning

* torch
* torch-geometric

Statistical Analysis

* scipy
* statsmodels

Visualization

* matplotlib
* seaborn

Additional Utilities

* tqdm
* joblib

Dependencies can be installed using:

pip install numpy pandas geopandas shapely libpysal esda scikit-learn lightgbm torch torch-geometric scipy statsmodels matplotlib seaborn tqdm joblib

For reproducibility, using a dedicated Python virtual environment is recommended.
