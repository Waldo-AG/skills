---
name: okx-data
description: "OKX Market Data API: spot, margin, futures, options. Real-time quotes, OHLCV, order books, funding rates, open interest. Multiple trading pairs (BTC, ETH, stablecoins). REST + WebSocket."
license: MIT
metadata:
  category: crypto, trading, okx, exchange
  language: es
  source: https://www.okx.com/docs-v5/en/
---

# OKX Data — Market Data API

Acceso a datos de mercado en vivo de **OKX** via REST API y WebSocket.
OKX es uno de los exchanges más grandes por volumen (cripto spot, futuros, opciones).

**Base URL:** `https://www.okx.com/api/v5`  
**WebSocket:** `wss://ws.okx.com:8443/ws/v5/public`  
**Autenticación:** No requiere para datos públicos (public endpoints).

---

## Endpoints principales

### 1. Tickers (últimas cotizaciones)

```bash
GET /market/tickers?instType=SPOT&uly=BTC-USD
```

| Parámetro | Valor | Descripción |
|-----------|-------|-------------|
| `instType` | SPOT, MARGIN, FUTURES, SWAP, OPTION | Tipo de instrumento |
| `uly` | BTC-USD, ETH-USD, etc. | Underlying para futuros/opciones |

**Retorna:** `instId`, `last`, `bid/ask`, `bidSz/askSz`, `high24h`, `low24h`, `vol24h`, `volCcy24h`, `ts`.

### 2. OHLCV (velas)

```bash
GET /market/candles?instId=BTC-USDT&bar=1m&limit=100
```

| Parámetro | Rango | Descripción |
|-----------|-------|-------------|
| `bar` | 1m, 5m, 15m, 30m, 1H, 4H, 1D, 1W, 1M | Período |
| `limit` | 1-300 (default 100) | Cantidad máxima |

**Retorna:** `[ts, o, h, l, c, vol, volCcy, volCcyQuote]`.

### 3. Order Book (depth)

```bash
GET /market/books?instId=BTC-USDT&sz=20
```

| Parámetro | Valor | Descripción |
|-----------|-------|-------------|
| `sz` | 5, 20, 50, 100 (default 20) | Profundidad bids/asks |

**Retorna:** `asks`, `bids`, `ts`.

### 4. Trades recientes

```bash
GET /market/trades?instId=BTC-USDT&limit=100
```

| Parámetro | Rango | Descripción |
|-----------|-------|-------------|
| `limit` | 1-500 (default 100) | Últimas N transacciones |

**Retorna:** `instId, tradeId, px, sz, side, ts`.

### 5. Funding Rates (perpetuos)

```bash
GET /public/funding-rate?instId=BTC-USDT-SWAP
```

**Retorna:** `instId, fundingRate, fundingTime, nextFundingTime`.

### 6. Open Interest (volumen abierto)

```bash
GET /public/open-interest?instId=BTC-USDT-SWAP
```

**Retorna:** `instId, oi, oiCcy, ts`.

### 7. Mark Price (precio de marcación)

```bash
GET /public/mark-price?instType=SWAP&uly=BTC-USD
```

**Retorna:** `instId, markPx, ts`.

---

## Rate Limits

- **Public endpoints:** 10 req/sec (por IP)
- **Private endpoints (con API key):** 10-40 req/sec según plan

---

## Ejemplo mínimo

```python
import requests
import json

# Ticker BTC-USDT
r = requests.get("https://www.okx.com/api/v5/market/tickers", 
                  params={"instType": "SPOT", "uly": "BTC-USDT"})
data = r.json()["data"]
print(json.dumps(data[0], indent=2))

# OHLCV últimas 100 velas de 1H
r = requests.get("https://www.okx.com/api/v5/market/candles",
                  params={"instId": "BTC-USDT", "bar": "1H", "limit": 100})
candles = r.json()["data"]
for ts, o, h, l, c, vol, volCcy, _ in candles:
    print(f"{ts}: {c} (vol: {vol})")
```

---

## WebSocket (real-time)

```python
import websocket
import json
import threading

def on_message(ws, msg):
    data = json.loads(msg)
    print(json.dumps(data, indent=2))

def on_error(ws, err):
    print(f"Error: {err}")

ws = websocket.WebSocketApp(
    "wss://ws.okx.com:8443/ws/v5/public",
    on_message=on_message,
    on_error=on_error
)

# Suscribirse a trades de BTC-USDT
def subscribe():
    ws.send(json.dumps({
        "op": "subscribe",
        "args": [{"channel": "trades", "instId": "BTC-USDT"}]
    }))

threading.Thread(target=ws.run_forever).start()
threading.Timer(1, subscribe).start()
```

---

## Pares disponibles (sample)

- **Spot:** BTC-USDT, ETH-USDT, BTC-USDC, ETH-USDC, SOL-USDT, etc.
- **Perpetuos:** BTC-USDT-SWAP, ETH-USDT-SWAP, etc.
- **Futuros expirables:** BTC-USD-240329, BTC-USDT-240329, etc.

Listar todos:
```bash
GET /public/instruments?instType=SPOT
GET /public/instruments?instType=SWAP
GET /public/instruments?instType=FUTURES
```

---

## Referencias

- [OKX API v5 Docs](https://www.okx.com/docs-v5/en/)
- [Market Data Endpoints](https://www.okx.com/docs-v5/en/#market-data)
- [WebSocket Channels](https://www.okx.com/docs-v5/en/#websocket-market-data)

