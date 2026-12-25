# RNN Stock Price Prediction

A notebook project that explores historical stock data for Amazon (AMZN), Alphabet (GOOGL), IBM, and Microsoft (MSFT), then prepares sequential windows and trains recurrent neural network models to predict closing prices.

## Project files

- `RNN_Stock_Price_Prediction_MADHUR_GUPTA.ipynb` — data exploration, preprocessing, SimpleRNN and advanced LSTM/GRU model experiments, and optional multi-target prediction.
- `RNN_Stocks_Data/` — the four CSV datasets used by the notebook.

## Run the notebook

1. Clone this repository and open the notebook from the repository root in JupyterLab, Jupyter Notebook, or Google Colab.
2. Install the packages listed in `requirements.txt` in the notebook's Python environment.
3. Run the notebook cells in order. The notebook reads the CSV files from the bundled `RNN_Stocks_Data/` directory.

Hyperparameter searches and neural network training can take substantial time and may require a TensorFlow-compatible environment.

## Data

Each CSV contains daily historical `Date`, `Open`, `High`, `Low`, `Close`, `Volume`, and `Name` columns for one stock. The notebook combines these files for its analysis and prediction workflow.
