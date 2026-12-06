# Stock Price Trend Prediction

A Streamlit application that predicts whether a stock's next-day trend will be UP or DOWN using a trained machine-learning classifier.

## Project structure

- `stock_predict (5).ipynb` - data preparation, model training, and evaluation
- `pred_sample.ipynb` - notebook used to generate the Streamlit app
- `app/app.py` - Streamlit prediction interface
- `app/stock_model.pkl` - serialized trained classifier
- `final Project (ppt).pptx` - project presentation

## Setup

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Run the application

```powershell
streamlit run app/app.py
```
