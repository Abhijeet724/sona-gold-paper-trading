# Sona: Gold Paper Trading

Flutter Android app for practising gold (XAU/USD) trading with live prices and virtual money. No broker, no real money.

## Features
- Live gold quotes and interactive candle charts (M1 to W1), crosshair, drawing tools, session levels, indicators
- Paper trading: market and pending orders, lot-based sizing, stop loss and take profit with projected P/L, portfolio and history views
- TP/SL alerts and notifications
- AI trade signals and an AI advice card (bring your own Groq API key in Settings)
- Strategy builder with backtesting (win rate, net points, equity curve)
- Practice replay: candles play forward, you call the direction, then see the result
- Technical summary gauge (moving averages and oscillators)
- Order bridge for the Friday voice assistant (paper trades only)

## Tech
Flutter, Dart, Kotlin (Android services), Swissquote public quote feed, Twelve Data candles (optional key), Supabase (optional backend), Groq API (optional).

## Run
```
flutter pub get
flutter run \
  --dart-define=SUPABASE_URL=your_supabase_url \
  --dart-define=SUPABASE_KEY=your_publishable_key \
  --dart-define=MARKET_DATA_API_KEY=your_twelve_data_key
```
All keys are build-time options. The repository contains no embedded secrets; the app's backend features need your own Supabase project.

## Test
```
flutter test
```
