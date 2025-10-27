# Neural-Network-Based Forex EAs – MetaTrader 5 Expert Advisors

A collection of neural-inspired Forex Expert Advisors (EAs) for MetaTrader 5 with volatility-adjusted trade management. These EAs use advanced pattern recognition combined with dynamic position sizing based on market volatility.

---

## 📋 Overview

Neural-network-based EAs with volatility-adjusted trade management. This repository contains three sophisticated Expert Advisors designed for automated forex trading with adaptive risk management:

1. **RemedyBot.mq5** – Neural-inspired multi-timeframe strategy with volatility-adjusted position sizing
2. **NedlaugEA.mq5** – Neural-inspired multi-timeframe pattern recognition with ATR-based risk management
3. **BuySellBot.mq5** – Neural-inspired stochastic strategy with dynamic volatility adjustment

### 🧠 Neural-Inspired Architecture

These EAs employ a neural-inspired approach to market analysis:
- **Pattern Recognition**: Multi-timeframe pattern analysis across D1, H4, H1, M30, M15, M5 timeframes
- **Signal Correlation**: Cross-validation of signals across multiple indicators and timeframes
- **Adaptive Learning**: Dynamic position sizing based on market volatility using ATR

---

## 🎯 RemedyBot – Neural-Inspired Multi-Timeframe EA

### Features
- **Neural-Inspired Analysis**: Multi-timeframe pattern recognition (M5, M15, D1)
- **Volatility-Adjusted Trading**: Dynamic position sizing using ATR
- **Indicators**: ZigZag, 50 EMA, Stochastic Oscillator, ADX, ATR
- **Trading Hours**: Configurable (default: 13:00-22:00)
- **Adaptive Risk Management**: ATR-based stop loss and take profit adjustment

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
- baseLotSize = 0.1              // Base lot size for position sizing
- volatilityMultiplier = 1.0     // Volatility adjustment factor
- maxTradesPerDirection = 2      // Max concurrent trades per direction
- stopLossBuffer = 20            // Buffer in points for stop loss
- StartHour = 13                 // Trading window start hour
- EndHour = 22                   // Trading window end hour
- adxThreshold = 20              // Minimum ADX for trend confirmation
- atrPeriod = 14                 // ATR calculation period
- atrMultiplier = 2.0            // ATR multiplier for SL/TP adjustment
```

### Volatility Adjustment

The EA dynamically adjusts position sizes based on market volatility:
- **Lower Volatility**: Increased position size for better profit potential
- **Higher Volatility**: Reduced position size for risk protection
- **ATR-Based SL/TP**: Stop loss and take profit levels adapt to market conditions

---

## 🔄 NedlaugEA – Neural-Inspired Multi-Timeframe Strategy

### Features
- **Neural-Inspired Pattern Recognition**: Six-timeframe analysis (D1, H4, H1, M30, M15, M5)
- **Volatility-Adjusted Management**: ATR-based dynamic position sizing
- **Indicators**: ZigZag, Stochastic Oscillator, ADX, ATR
- **Trading Hours**: Configurable (default: 09:00-17:00)
- **Advanced Signal Convergence**: All timeframes must align for trade entry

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
- BaseLotSize = 0.1                // Base lot size for volatility adjustment
- VolatilityMultiplier = 1.0      // Volatility scaling factor
- TradeStartTime = "09:00"        // Trading session start
- TradeEndTime = "17:00"          // Trading session end
- StopLossBufferPips = 5.0        // Stop loss buffer in pips
- ADXThreshold = 25                // Minimum ADX for strong trend
- MaxTradesPerDir = 1              // Max trades per direction
- ATRPeriod = 14                   // ATR calculation period
- ATRMultiplier = 2.0             // ATR multiplier for SL/TP
```

### Neural-Inspired Pattern Recognition

The EA evaluates patterns across six timeframes:
- **Daily Trend**: Identifies primary market direction
- **Intraday Confluence**: H4, H1, M30, M15, M5 must confirm
- **Signal Strength**: ADX validates trend strength before entry

---

## 📈 BuySellBot – Neural-Inspired Stochastic Strategy

### Features
- **Neural-Inspired Stochastic Analysis**: Dual-timeframe stochastic pattern recognition (M30, M5)
- **Volatility-Adjusted Position Sizing**: ATR-based dynamic lot calculation
- **Indicators**: ZigZag, Stochastic Oscillator, ATR
- **Trading Hours**: Configurable (default: 08:00-18:00)
- **Adaptive Risk Management**: Volatility-adjusted SL/TP levels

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
- TradeStartTime = "08:00"           // Trading session start
- TradeEndTime = "18:00"             // Trading session end
- BaseLotSize = 0.1                  // Base lot size
- VolatilityMultiplier = 1.0         // Volatility adjustment factor
- MaxTradesPerSignal = 1             // Max trades per signal
- StopLossBufferPips = 0             // Additional SL buffer
- TakeProfitPips = 40                // Take profit in pips
- StopLossPips = 10                  // Stop loss in pips
- ATRPeriod = 14                     // ATR calculation period
- ATRMultiplier = 2.0                // ATR scaling for SL/TP
```

### Volatility-Adjusted Trading

- **Dynamic Position Sizing**: Lot size automatically adjusts based on ATR
- **Adaptive SL/TP**: Stop loss and take profit levels scale with volatility
- **Risk Protection**: Reduces position size in high volatility conditions

---

## 📁 File Structure

```
Forex AI Signal EA/
├── RemedyBot.mq5        # Neural-inspired EA with volatility-adjusted trading
├── NedlaugEA.mq5        # Neural-inspired multi-timeframe with ATR risk management
├── BuySellBot.mq5       # Neural-inspired stochastic bot with volatility adjustment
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
   - `ZigZag` indicator must be available in your `MQL5/Indicators/` directory
   - ATR (Average True Range) is built-in to MT5

---

## ⚙️ Requirements

- **Platform**: MetaTrader 5 (Build 3000+)
- **Broker**: Any broker supporting MT5 with fast execution
- **Indicators**: ZigZag (custom indicator must be installed), ATR (built-in)
- **Timeframe**: Works on all symbols, optimized for major currency pairs (EUR/USD, GBP/USD, USD/JPY)
- **Volatility Data**: Requires historical data for ATR calculation (minimum 14 bars)

---

## ⚠️ Risk Disclaimer

**IMPORTANT**: These Expert Advisors are provided for educational and research purposes only.

- Past performance does not guarantee future results
- Forex trading involves substantial risk of loss
- Always test EAs on demo accounts before live trading
- Use appropriate risk management and never risk more than you can afford to lose
- The developers assume no responsibility for any financial losses

---

## 🧠 Neural-Inspired Features

### Pattern Recognition
- **Multi-Timeframe Convergence**: Signals validated across multiple timeframes
- **Cross-Indicator Validation**: Multiple technical indicators must align
- **Adaptive Signal Scoring**: Signals weighted by market conditions

### Volatility-Adjusted Trade Management
- **ATR-Based Position Sizing**: Dynamically adjusts lot size based on volatility
- **Volatility Scaling**: Reduces risk in high volatility, increases exposure in low volatility
- **Adaptive SL/TP**: Stop loss and take profit levels adjust to market volatility
- **Risk Calibration**: Automatically protects capital during volatile periods

## 📝 Notes

- **Demo Testing**: Always test EAs on demo accounts first
- **Risk Management**: Volatility adjustment helps manage risk automatically
- **Market Conditions**: EAs perform best in trending markets with measurable volatility
- **Monitoring**: Check ATR values and position sizes regularly
- **Broker Compatibility**: Ensure your broker allows automated trading and provides ATR data
- **Volatility Factors**: Higher volatility = smaller position sizes (more conservative)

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