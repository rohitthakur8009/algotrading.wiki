# High Level Design

## Background:
This document describes the high level components of the planned trading system. The idea of the application is to generate buy and sell trade signals for the observed tickers. We will build independent recommendation and trade execution systems and will then build a orchestrator to facilitate the E2E integration.

## Recommendation System:

The basic purpose of the recommendation system is to generate the trade signals. The signal will be expressed as a integer between 0-99 where the lower bound represents the buy signal and the upper bound represents a sell signal.

Inputs:
 * Stock Price Data
 * Window
 * Feature Sets:
    * Bollinger Bands
    * RSI
    * Volume
    * MACD_Histogram

The recommendation system will use the LSTM algorithm to generate the recommendation values

## Trade Execution Module:
### Trade API:
The trade execution system will be responsible to execute the trades. It will be split in the Trade API and Trade Manager layer.
The API layer will be responsible to integrate with the broker APIs for authentication, fetch current assets and positions and buy and sell order submission, edit and cancellation for different order types.

### Trade Manager:
The trade manager will be built on top of the trade execution system to provide an easy interface to execute the trade actions.


## Data Generation Module:


## Orchestration System:


## Configuration Manager:


## Reporting and Audit Module:







