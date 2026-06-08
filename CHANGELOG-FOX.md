# Fox Trading Extensions — CHANGELOG

Esta rama (`fox-trading-extensions`) agrega skills especializados para trading cuantitativo, criptografía y DeFi al repositorio base de `gauss314/skills`.

---

## ✨ Nuevos Skills Agregados

### 1. **OKX Data** (`skills/okx-data/`)
- **Descripción:** Market data API de OKX en tiempo real
- **Endpoints:** Tickers, OHLCV, order books, funding rates, open interest
- **Tipos de instrumento:** Spot, margin, futuros, opciones, swaps
- **Autenticación:** No requiere API key para datos públicos
- **Rate limit:** 10 req/sec por IP
- **Ventaja:** Uno de los exchanges más grandes por volumen cripto

### 2. **Rootstock DeFi** (`skills/rootstock-defi/`)
- **Descripción:** Interacción con aplicaciones descentralizadas en Rootstock (RSK)
- **Librerías:** Web3.py
- **Funcionalidades:**
  - Swaps en Sovryn (AMM nativo de RSK)
  - Lending protocol (borrow DLLR)
  - Provisión de liquidez (pools LP)
  - Bridges cross-chain (cBridge, RIF Bridge)
  - Monitoreo de portfolio DeFi
- **Ventaja:** RSK es Bitcoin sidechain con smart contracts

### 3. **Bitcoin Lightning Network** (`skills/bitcoin-lightning/`)
- **Descripción:** Pagos rápidos y de bajo costo en Bitcoin via Lightning Network
- **Node software:** LND (Lightning Network Daemon)
- **Funcionalidades:**
  - Gestión de canales (abrir, cerrar, rebalancear)
  - Crear e invoices
  - Pagar invoices con routing automático
  - Estimar fees de ruta
  - Monitoreo real-time de transacciones (gRPC stream)
- **Ventaja:** Escala Bitcoin a millones de TPS con finality de segundos

### 4. **AR Bonds Yield** (`skills/ar-bonds-yield/`)
- **Descripción:** Análisis de renta fija argentina (TIR, duration, convexidad)
- **Bonos cubiertos:**
  - Soberanos USD (AL30, AL35, GD29, GD30, GD46)
  - Soberanos ARS (BONDO, LECAP, BONCER)
  - Corporativos (GALICIA, YPF, Enel ON, etc.)
- **Cálculos:**
  - TIR (Yield To Maturity) via Newton-Raphson
  - Modified Duration (sensibilidad a yields)
  - Convexidad (curvatura precio-yield)
  - Yield curves interpoladas
  - Spreads (vs benchmarks internacionales)
  - Tablas de amortización
- **Integración:** MAE API para curvas vivas

### 5. **Backtest + Portfolio Integration** (`skills/backtest-portfolio-integration/`)
- **Descripción:** Pipeline completo: diseño → optimización → backtesting → reportes
- **Workflow:**
  1. Cargar históricos (BYMA, Yahoo Finance, etc.)
  2. Diseñar estrategia (indicadores, reglas entrada/salida)
  3. Optimizar pesos (Markowitz, Black-Litterman, HRP)
  4. Backtestear con pesos optimizados
  5. Generar reportes (Sharpe, MaxDD, ratios, risk parity)
- **Comparación:** Optimized vs Equal-Weight
- **Risk Attribution:** Cuánto riesgo contribuye cada activo
- **Ventaja:** Integra los dos skills hermanos (`backtesting` y `portfolio`)

---

## 📊 Matriz de Cobertura

| Categoría | Skills | Cobertura |
|-----------|--------|-----------|
| **Data Global** | FRED, Alpha Vantage, Yahoo, SEC, Alpaca, Finnhub, Finviz, Macrotrends, MarketScreener, MarketWatch, CompaniesMarketCap, SimplyWallSt, EarningsWhispers, Barchart, Nasdaq, CBOE, Investing.com, Morningstar, TradingView, Google Finance | 20 providers |
| **Data Argentina** | BCRA Macro, Data912, MAE, BYMA, CAFCI, INDEC, **AR Bonds Yield** | 7 providers |
| **Crypto/DeFi** | **OKX Data**, **Rootstock DeFi**, **Bitcoin Lightning** | 3 providers |
| **Brokers** | Alpaca Trading, Primary (Matba ROFEX) | 2 providers |
| **Tools** | Option Pricing, Backtesting, Portfolio, **Integration** | 4 frameworks |

---

## 🔗 Interdependencias

```
okx-data/
  ↓ (feeds)
backtest-portfolio-integration/
  ├→ backtesting/ (ratios, indicators, engine)
  ├→ portfolio/ (Markowitz, BL, HRP optimization)
  └→ ar-bonds-yield/ (optional: fixed income allocation)

rootstock-defi/
  ↓ (for DeFi strategies)
backtest-portfolio-integration/
  └→ portfolio/ (optimize RSK positions)

bitcoin-lightning/
  ↓ (for payment routing)
(standalone, no backtest dependency)

ar-bonds-yield/
  ↓ (uses)
byma/ (BYMA API for live bonds)
mae/ (MAE API for yield curves)
```

---

## 🚀 Instalación Recomendada

Por perfil de Hermes:

### **tradingr** (Research)
```bash
npx skills add gauss314/skills --skill bcra-macro
npx skills add gauss314/skills --skill byma
npx skills add gauss314/skills --skill indec
npx skills add gauss314/skills --skill fred-macro
npx skills add gauss314/skills --skill yahoo-finance
npx skills add gauss314/skills --skill google-finance
npx skills add gauss314/skills --skill okx-data
npx skills add gauss314/skills --skill ar-bonds-yield
npx skills add gauss314/skills --skill backtesting
npx skills add gauss314/skills --skill portfolio
```

### **tradingdev** (Bot Development)
```bash
npx skills add gauss314/skills --skill option-pricing
npx skills add gauss314/skills --skill backtesting
npx skills add gauss314/skills --skill portfolio
npx skills add gauss314/skills --skill backtest-portfolio-integration
npx skills add gauss314/skills --skill alpaca-data
npx skills add gauss314/skills --skill alpaca-trading
npx skills add gauss314/skills --skill okx-data
npx skills add gauss314/skills --skill rootstock-defi
```

### **tradingops** (Monitoring + Execution)
```bash
npx skills add gauss314/skills --skill byma
npx skills add gauss314/skills --skill primary
npx skills add gauss314/skills --skill okx-data
npx skills add gauss314/skills --skill alpaca-trading
npx skills add gauss314/skills --skill bitcoin-lightning
npx skills add gauss314/skills --skill rootstock-defi
```

---

## 📝 Notas de Implementación

### OKX Data
- **WebSocket:** Usar threading para suscripciones en tiempo real
- **Rate limit:** Respectar 10 req/sec; implementar backoff exponencial
- **Pares:** Listar todos con `GET /public/instruments?instType=SPOT`

### Rootstock DeFi
- **RPC node:** Usar `https://public-node.rsk.co` para mainnet
- **Gas:** Costo muy bajo (~0.0001 BTC/tx)
- **MetaMask:** Agregar red manualmente (Chain ID 30)
- **Wallets sin KYC:** Compatible con hardware wallets vía WalletConnect

### Bitcoin Lightning
- **LND setup:** Requiere Bitcoin Core + LND daemon + macaroon auth
- **Certificados SSL:** Usar los generados por LND, no reutilizar
- **Monitoreo:** gRPC stream más eficiente que polling REST

### AR Bonds Yield
- **TIR solver:** Newton-Raphson con seed inicial 5%
- **Cupones:** Prestar atención a periodicidad (anual, semestral, etc.)
- **Spreads:** Comparar vs US Treasuries misma duración

### Backtest + Portfolio Integration
- **Rebalanceo:** Soporta frecuencias (daily, weekly, monthly, quarterly)
- **Constraints:** Markowitz acepta limites de peso por activo
- **Validación:** Suite 31-check integrada

---

## ✅ Testing

Cada skill incluye:
- Ejemplos ejecutables en SKILL.md
- Referencias a APIs oficiales
- Casos de uso reales (ALs, CEDEARs, opciones, etc.)

Validación:
```bash
# Backtesting: 33 checks
py skills/backtesting/scripts/validate.py

# Portfolio: 28 tests
py skills/portfolio/tests/test_portfolio.py

# Option pricing: validate vs Hull
py skills/option-pricing/scripts/option_pricing.py validate
```

---

## 🔄 Merge Upstream

Para traer cambios del repo original:
```bash
git fetch origin main
git merge origin/main --no-edit
# Resolver conflictos si hay (poco probable en nuevos skills)
```

---

## 📋 Roadmap Futuro

- [ ] **Invertironline Trading** (broker AR adicional)
- [ ] **Portfolio Personal Trading** (broker AR)
- [ ] **Coingecko Crypto Data** (alternativa lightweight a OKX)
- [ ] **Arbitrage Detection** (cross-exchange spreads)
- [ ] **Options Greeks Heatmap** (visual)
- [ ] **Curve Fitting** (para yield curves, vol smiles)
- [ ] **ML Models** (LSTM para forecasting, XGBoost para scoring)

---

## 📧 Contribuciones

Esta rama es **fork local** de Fox para extensiones internas.
Para contribuciones upstream → hacer PR al repo original (`gauss314/skills`).

---

**Última actualización:** 2026-06-08  
**Branch:** `fox-trading-extensions`  
**Skills agregados:** 5  
**Total skills en repo:** 28  
