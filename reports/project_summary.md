# Project Summary: GMV Drop Analysis and Sales Forecasting Demo

## Objective

This report summarizes a reproducible demo analysis using synthetic e-commerce transaction data. The goal is to diagnose a designed GMV decline and demonstrate a simple forecasting workflow without exposing any confidential source data.

## Synthetic Data Design

The dataset contains mock transaction-level records from January 2024 to December 2025. It includes order, product, customer, country, region, category, price, discount, and line-level GMV fields. The designed decline occurs from April 2025 to June 2025, driven by lower order volume, lower Electronics mix, and weaker demand from selected countries.

## Main Results

- GMV changed from $245,931 in April 2025 to $92,244 in June 2025, a decline of 62.5%.
- Electronics was the largest category contributor to the decline.
- United States was the largest country contributor to the decline.
- Order volume changed by -50.8% and AOV changed by -23.7% over the same period.
- Active customers changed by -41.6%, supporting the order-volume diagnosis.
- The forecasting section compares ETS and SARIMA by default, with Prophet included automatically when the optional package is installed. In this synthetic run, SARIMA achieved the lowest holdout RMSE and was used for the six-month forecast.

## Interpretation

Because the dataset is synthetic, these findings are not real business conclusions. They demonstrate how to structure a business analysis: define a baseline and drop period, decompose GMV into operational drivers, localize the decline by category and geography, compare forecasting models, and explain forecast limitations.
