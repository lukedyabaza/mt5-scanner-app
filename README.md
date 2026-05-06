OUT SPACE-scanner-app
Trading scanner app (signals only)
import yfinance as yf
import pandas as pd

def get_trend():
    # Get BTC data
    data = yf.download("BTC-USD", interval="5m", period="1d")

    # Get recent highs and lows
    highs = data['High'].tail(5)
    lows = data['Low'].tail(5)

    # Check structure
    if highs.is_monotonic_increasing and lows.is_monotonic_increasing:
        return "BULLISH"

    elif highs.is_monotonic_decreasing and lows.is_monotonic_decreasing:
        return "BEARISH"

    else:
        return "RANGING"


def get_signal():
    trend = get_trend()

    if trend == "BULLISH":
        return {
            "trend": trend,
            "message": "Look for BUY setups only"
        }

    elif trend == "BEARISH":
        return {
            "trend": trend,
            "message": "Look for SELL setups only"
        }

    else:
        return {
            "trend": trend,
            "message": "WAIT - No clear direction"
        }
        yfinance
pandaS
