# Short-term temperature forecasting for Jyväskylä with ARIMA

Can a simple ARIMA model forecast the next 24 hours of temperature better
than the simplest guess, "repeat the last value"? Tested on hourly measured
temperature in Jyväskylä, 14 Nov - 14 Dec 2026, on each of the last 7 days.

![Results](linkedin_main.png)

## Result
Mean absolute error over 7 test days:
- ARIMA(1,1,1)x(1,0,0,24): 0.98 C
- ARIMA(2,1,0): 0.99 C
- ARIMA(2,1,0)x(0,1,1,24): 1.16 C
- Naive, repeat last value: 1.22 C

The two best models were about 20% better than the naive forecast.

![Forecast](linkedin_forecast.png)

## Limitations
- One month, one station, winter weather only.
- The two best models are practically equal (0.01 C difference).
- Forecasts are almost flat. Sudden weather changes are not predicted.
- Seven test days is a small sample.

## Data
Finnish Meteorological Institute open data (hourly 2 m temperature).
The notebook downloads it with fixed dates, so results are reproducible.
A copy is saved in fmi_jyvaskyla_hourly.csv.

## How to run
pip install -r requirements.txt
Then open jyvaskyla_arima.ipynb and run all cells.

## AI use
I used an AI assistant (Claude) for guidance and feedback while building
this project. I ran the code and checked the results myself.
