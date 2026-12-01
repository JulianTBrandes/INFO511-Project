# Predicting the Success of Himalayan Mountaineering Expeditions

## Overview
This project investigates how accurately the probability of a successful Himalayan mountaineering expedition can be predicted using expedition characteristics and peak-related factors.

A logistic regression model is implemented using the Newton-Raphson method to estimate the probability of expedition success. The model is evaluated using a test dataset and metrics such as accuracy, precision, recall, and F1-score.

## Dataset
The data comes from the [Himalayan Database](https://www.himalayandatabase.com/), an archive documenting mountaineering expeditions in the Nepal Himalayas.

The following variables are used:

- `SEASON`: Season in which the expedition took place.
- `SUCCESS`: Whether the expedition was successful.
- `TOTMEMBERS`: Total number of expedition members.
- `TOTHIRED`: Total number of hired personnel.
- `O2USED`: Whether supplemental oxygen was used.
- `STDRTE`: Whether the standard route was used.
- `PKNAME`: Name of the mountain peak.
- `HEIGHTM`: Height of the mountain in metres.

## Requirements

The project uses Python and the following packages:

- pandas
- numpy
- matplotlib
- scikit-learn

Install the required packages using:

```bash
pip install pandas numpy matplotlib scikit-learn