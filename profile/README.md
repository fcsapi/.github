<!--<p align="center">
  <a href="https://fcsapi.com">
    <img src="https://fcsapi.com/assets/images/logo.png" alt="FCS API" width="200">
  </a>
</p>-->

<h3 align="center">Real-Time Financial Market Data API</h3>

<p align="center">
  Forex · Crypto · Stocks · Commodities · Indices
</p>

<p align="center">
  <a href="https://fcsapi.com">Website</a> ·
  <a href="https://fcsapi.com/document/forex-api">Docs</a> ·
  <a href="https://fcsapi.com/dashboard">Get API Key</a> ·
  <a href="https://fcsapi.com/document/socket-api">WebSocket</a>
</p>

---

### About FCS API

**[FCS API](https://fcsapi.com)** provides real-time and historical market data through simple REST and WebSocket APIs. Built for developers who need reliable financial data — from forex pairs and crypto prices to stock fundamentals and technical indicators.

**4,000+** forex pairs · **50,000+** crypto coins · **125,000+** global stocks · **Real-time** WebSocket streaming

---

### What You Can Build

🔹 **Trading bots** — Real-time price feeds with WebSocket streaming  
🔹 **Portfolio trackers** — Live prices, historical charts, and performance data  
🔹 **Financial dashboards** — Screeners, heatmaps, and market analysis tools  
🔹 **Currency converters** — 150+ currencies with live exchange rates  
🔹 **Market analysis tools** — Technical indicators, pivot points, and signals  

---

### REST API Client Libraries

Official client libraries for all major languages:

| Repository | Language | Install |
|-----------|----------|---------|
| **[rest-api-python](https://github.com/fcsapi/rest-api-python)** | Python | `pip install fcsapi` |
| **[rest-api-php](https://github.com/fcsapi/rest-api-php)** | PHP | `composer require fcsapi/fcsapi` |
| **[rest-api-js](https://github.com/fcsapi/rest-api-js)** | JavaScript | `npm install fcsapi` |
| **[rest-api-csharp](https://github.com/fcsapi/rest-api-csharp)** | C# | NuGet: `FcsApi` |
| **[rest-api-java](https://github.com/fcsapi/rest-api-java)** | Java | Maven / Gradle |

### WebSocket Client Libraries

Real-time streaming clients with auto-reconnect:

| Repository | Language |
|-----------|----------|
| **[websocket-js](https://github.com/fcsapi/websocket-js)** | JavaScript / Node.js |
| **[websocket-php](https://github.com/fcsapi/websocket-php)** | PHP |
| **[websocket-csharp](https://github.com/fcsapi/websocket-csharp)** | C# / .NET |
| **[websocket-python](https://github.com/fcsapi/websocket-python)** | Python |

### Other Tools

| Repository | Description |
|-----------|-------------|
| **[chart-js](https://github.com/fcsapi/chart-js)** | Advanced JS charting library with 60+ technical indicators and drawing tools |
| **[token-generator](https://github.com/fcsapi/token-generator)** | Secure HMAC-SHA256 token generator in 10 programming languages |

---

### Quick Start

```python
from fcsapi import FcsApi

fcsapi = FcsApi('YOUR_API_KEY')

# Forex — live price
response = fcsapi.forex.get_latest_price('EURUSD')

# Crypto — live price
response = fcsapi.crypto.get_latest_price('BINANCE:BTCUSDT')

# Stocks — live price
response = fcsapi.stock.get_latest_price('NASDAQ:AAPL')
```

Get your free API key → **[fcsapi.com/dashboard](https://fcsapi.com/dashboard)**

---

### API Coverage

| Market | Coverage | Data Available |
|--------|----------|----------------|
| **Forex** | 4,000+ pairs | Live prices, historical OHLCV, cross rates, commodities, technical analysis, pivot points |
| **Crypto** | 50,000+ coins | Prices from Binance, Coinbase & more, market cap, rank, coin data, converter |
| **Stocks** | 125,000+ stocks | Prices, earnings, dividends, balance sheet, income, fundamentals |
| **Indices** | Global indices | Real-time prices, historical data, performance metrics |
| **Economy** | 50+ countries | Economic calendar, events, impact ratings |

---

### Documentation

| Resource | Link |
|----------|------|
| Forex API | [fcsapi.com/document/forex-api](https://fcsapi.com/document/forex-api) |
| Crypto API | [fcsapi.com/document/crypto-api](https://fcsapi.com/document/crypto-api) |
| Stock API | [fcsapi.com/document/stock-api](https://fcsapi.com/document/stock-api) |
| WebSocket API | [fcsapi.com/document/socket-api](https://fcsapi.com/document/socket-api) |
| Dashboard | [fcsapi.com/dashboard](https://fcsapi.com/dashboard) |

---

### Connect With Us

<p>
  <a href="https://x.com/FcsApi"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X (Twitter)"></a>&nbsp;
  <a href="https://www.facebook.com/fcsapi"><img src="https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white" alt="Facebook"></a>&nbsp;
  <a href="https://www.instagram.com/fcsapi"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"></a>
</p>

**Website** — [fcsapi.com](https://fcsapi.com) · **Email** — support@fcsapi.com

> FCS API also powers **[Vunelix](https://vunelix.com)** — a free financial data platform with screeners, heatmaps, charts, and embeddable widgets.

---

<p align="center">
  <sub>Built with ❤️ by the FCS API team — Reliable financial data for developers worldwide.</sub>
</p>
