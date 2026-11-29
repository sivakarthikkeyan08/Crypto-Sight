# CryptoSight: Project and Model Documentation

## 1. Project overview

CryptoSight is a Django web application for viewing cryptocurrency price forecasts. It supports ADA, AVAX, BNB, BTC, DOGE, ETH, SOL and XRP, with hourly and daily prediction options. Binance supplies the market data; saved TensorFlow/Keras LSTM models generate forecasts. Prices are displayed in INR using the `USD_TO_INR` environment setting.

## 2. Data and preprocessing

**Data source and fields.** The prediction code requests Binance USDT-market candlesticks (`klines`). It uses the most recent 24 hourly candles or 30 daily candles. Each candle contributes open, high, low, close and traded volume. OHLC prices are converted from USDT to INR by multiplying by the configured USD-to-INR rate; volume is retained as provided. Candle close time becomes the time index. The latest ticker price is also requested for display, with the most recent candle close used if that request is unavailable.

**Input preparation.** Before inference, the application:

1. Selects the five OHLCV columns and converts the price and volume fields to numeric values.
2. Applies the saved scaler associated with the selected cryptocurrency and timeframe.
3. Forms a chronological sequence of the latest 24 scaled rows for hourly inference or 30 for daily inference, and adds a batch dimension for Keras.
4. Predicts one next step at a time. For forecasts beyond one step, each predicted row is appended to the input sequence and reused to predict the next row (recursive, multi-step forecasting).
5. Inverse-transforms the predictions so the output is back in the original feature scale.

The repository contains separate `.keras` model files and scaler files for each supported coin and timeframe. The scaler type and its fitting procedure are not specified in the application code; the training pipeline is not included here.

## 3. LSTM model: configuration and rationale

At runtime, TensorFlow/Keras loads the saved model for the chosen coin and interval. The input is a time-ordered sequence of five features (OHLCV); the model returns the next row of those features. Separate hourly and daily models allow each forecast frequency to use its corresponding trained artifact.

LSTMs are recurrent neural networks designed to learn patterns across ordered sequences. Their gated memory can retain or discard information over time, making them a reasonable model choice for sequential price data. The application uses the model for short-term forecasting; it does not establish that an LSTM will outperform simpler forecasting methods.

**Training details are not present in this repository.** The source does not define the LSTM layer sizes, number of layers, optimizer, loss function, epoch count, batch size, training/validation split, or training metrics. Those settings should be documented from the original training code or experiment records rather than inferred from the saved model files.

## 4. Evaluation and accuracy improvement

When a prediction reaches its target time, a background task obtains the corresponding Binance candle close and saves it as the actual price. The prediction history then calculates a per-prediction percentage:

`100 × (1 − |actual − predicted| / actual)`

The result is bounded between 0% and 100%. This is a retrospective, individual prediction score—not an aggregate test-set metric. The displayed confidence level is a separate rule-based estimate using volatility, forecast horizon, recent trend and data count; it is not a measured probability or model accuracy. The repository does not calculate or report aggregate MAE, RMSE or MAPE.

To improve accuracy reliably:

- Build a larger historical dataset and retrain the hourly and daily models on their matching frequencies.
- Use time-ordered train, validation and test splits (never random shuffling for time series), followed by walk-forward backtesting.
- Report MAE and RMSE in INR and MAPE where actual prices are non-zero; compare against a simple baseline such as “next price equals latest price.”
- Tune the sequence length, model size, learning rate, batch size and training duration using validation data, then evaluate once on an untouched test period.
- Test whether added features (for example returns, volatility or volume changes) improve out-of-sample results, and monitor error by coin, horizon and market condition.

These are recommended next steps; they are not currently implemented as a model-training or optimization workflow in this repository.

## 5. Website technology: Django, Celery and Redis

- **Django** serves the website, handles URLs, templates, authentication and database access. It keeps web and application logic in one Python framework.
- **Celery** runs prediction and actual-price update work outside the web request/response cycle. This prevents API calls and model inference from having to complete before the page request can return. Celery Beat periodically schedules checks for predictions whose target time has passed.
- **Redis** is configured as Celery’s message broker and result backend. It passes tasks between Django and Celery workers and stores task results, keeping background processing decoupled from the web server.

This separation makes potentially slow forecasting and price lookups run asynchronously while Django remains responsible for the user-facing site.
