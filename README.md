# Forex AI Signal EAs – MetaTrader 5 Expert Advisors

A collection of advanced Forex Expert Advisors (EAs) for MetaTrader 5, using AI-driven signal analysis with multiple technical indicators and multi-timeframe strategies.

---

## 📋 Overview

This repository contains three sophisticated Expert Advisors designed for automated forex trading:

1. **RemedyBot.mq5** – Multi-timeframe strategy with ZigZag, EMA, Stochastic, and ADX
2. **NedlaugEA.mq5** – Comprehensive multi-timeframe ZigZag and Stochastic strategy
3. **BuySellBot.mq5** – Simplified two-timeframe Stochastic and ZigZag strategy

---

## 🎯 RemedyBot – Advanced Multi-Timeframe EA

### Features
- **Multi-timeframe Analysis**: M5, M15, D1
- **Indicators**: ZigZag, 50 EMA, Stochastic Oscillator, ADX
- **Trading Hours**: Configurable (default: 13:00-22:00)
- **Risk Management**: Configurable lot size, max trades per direction, stop loss buffer

### Strategy Logic

#### Buy Signal
- ✅ Price is above 50 EMA (D1) - bullish trend
- ✅ Stochastic crosses above 20 on both M5 and M15
- ✅ ADX > 20 (strong trend confirmation)
- ✅ ZigZag levels used for stop loss and take profit

#### Sell Signal
- ✅ Price is below 50 EMA (D1) - bearish trend
- ✅ Stochastic crosses below 80 on both M5 and M15
- ✅ ADX > 20 (strong trend confirmation)
- ✅ ZigZag levels used for stop loss and take profit

### Input Parameters
```cpp
- lotSize = 0.1
- maxTradesPerDirection = 2
- stopLossBuffer = 20
- StartHour = 13
- EndHour = 22
- adxThreshold = 20
```

---

## 🔄 NedlaugEA – Multi-Timeframe ZigZag Strategy

### Features
- **Multi-timeframe Analysis**: D1, H4, H1, M30, M15, M5
- **Indicators**: ZigZag, Stochastic Oscillator, ADX
- **Trading Hours**: Configurable (default: 09:00-17:00)
- **Advanced Signal Filtering**: Multiple timeframes must align

### Strategy Logic

#### Buy Signal
- ✅ Daily timeframe shows bullish stochastic and two bullish candles
- ✅ H4, H1, M30, M15, M5 all confirm bullish momentum
- ✅ ZigZag support/resistance levels validated across timeframes
- ✅ ADX > 25 (strong trend)

#### Sell Signal
- ✅ Daily timeframe shows bearish stochastic and two bearish candles
- ✅ H4, H1, M30, M15, M5 all confirm bearish momentum
- ✅ ZigZag support/resistance levels validated across timeframes
- ✅ ADX > 25 (strong trend)

### Input Parameters
```cpp
- LotSize = 0.1
- TradeStartTime = "09:00"
- TradeEndTime = "17:00"
- StopLossBufferPips = 5.0
- ADXThreshold = 25
- MaxTradesPerDir = 1
```

---

## 📈 BuySellBot – Simplified Stochastic Strategy

### Features
- **Two-Timeframe Analysis**: M30, M5
- **Indicators**: ZigZag, Stochastic Oscillator
- **Trading Hours**: Configurable (default: 08:00-18:00)
- **Simple Signal Logic**: Faster execution for rapid market movements

### Strategy Logic

#### Buy Signal
- ✅ Stochastic on M30 < 20 (oversold)
- ✅ Stochastic on M5 < 20 (oversold)
- ✅ ZigZag shows higher lows on M30

#### Sell Signal
- ✅ Stochastic on M30 > 80 (overbought)
- ✅ Stochastic on M5 > 80 (overbought)
- ✅ ZigZag shows lower highs on M30

### Input Parameters
```cpp
- TradeStartTime = "08:00"
- TradeEndTime = "18:00"
- LotSize = 0.1
- MaxTradesPerSignal = 1
- StopLossBufferPips = 0
- TakeProfitPips = 40
- StopLossPips = 10
```

---

## 📁 File Structure

```
Forex AI Signal EA/
├── RemedyBot.mq5        # Multi-timeframe EA with EMA, ZigZag, Stochastic, ADX
├── NedlaugEA.mq5        # Comprehensive multi-timeframe ZigZag strategy
├── BuySellBot.mq5       # Simplified two-timeframe Stochastic strategy
└── README.md            # This file
```

---

## 🚀 Installation

1. **Copy EA Files**: 
   - Copy `.mq5` files to `MQL5/Experts/` directory

2. **Compile in MetaEditor**:
   - Open MetaEditor (F4 in MT5)
   - Compile each EA file

3. **Attach to Chart**:
   - Drag and drop EA onto your trading chart
   - Configure input parameters
   - Enable AutoTrading

4. **Required Indicators**:
   - Ensure `ZigZag` indicator is available in your `MQL5/Indicators/` directory

---

## ⚙️ Requirements

- **Platform**: MetaTrader 5
- **Broker**: Any broker supporting MT5
- **Indicators**: ZigZag (custom indicator must be installed)
- **Timeframe**: Works on all symbols, optimized for major currency pairs

---

## ⚠️ Risk Disclaimer

**IMPORTANT**: These Expert Advisors are provided for educational and research purposes only.

- Past performance does not guarantee future results
- Forex trading involves substantial risk of loss
- Always test EAs on demo accounts before live trading
- Use appropriate risk management and never risk more than you can afford to lose
- The developers assume no responsibility for any financial losses

---

## 📝 Notes

- **Demo Testing**: Always test EAs on demo accounts first
- **Risk Management**: Adjust lot sizes according to your risk tolerance
- **Market Conditions**: EAs perform best in trending markets
- **Monitoring**: Regularly monitor EA performance and adjust parameters as needed
- **Broker Compatibility**: Ensure your broker allows automated trading

---

## 📧 Support & Contributions

This project is open for improvements and contributions. Feel free to:
- Report issues
- Suggest enhancements
- Fork and create your own versions

---

## 📄 License

This project is provided as-is for educational purposes. Use at your own risk.

---