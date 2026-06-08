---
name: backtest-portfolio-integration
description: "Integración backtesting + portfolio optimization: diseñar estrategia, optimizar pesos con Markowitz/BL/HRP, backtestear, generar reportes (Sharpe, drawdown, ratios, risk contribution)."
license: MIT
metadata:
  category: trading, backtesting, portfolio, quantitative
  language: es
---

# Backtesting + Portfolio Integration — Workflow Completo

Skill que integra los skills `backtesting` y `portfolio` en un pipeline de **diseño → optimización → validación**.

Permite:
1. Diseñar estrategia (activos, indicadores, reglas)
2. Optimizar composición (Markowitz/Black-Litterman/HRP)
3. Backtestear estrategia optimizada
4. Generar reportes con métricas integradas

---

## Workflow típico

```
[1. Data] → [2. Design] → [3. Optimize] → [4. Backtest] → [5. Report]
```

| Etapa | Qué hace | Skills |
|-------|----------|--------|
| **1. Data** | Traer activos históricos (BYMA, Yahoo, etc.) | `bcra-macro`, `byma`, `yahoo-finance` |
| **2. Design** | Elegir activos, indicadores, reglas de entrada/salida | Manual o template |
| **3. Optimize** | Calcular pesos óptimos (Markowitz/BL/HRP) | `portfolio` |
| **4. Backtest** | Simular estrategia con pesos optimizados | `backtesting` |
| **5. Report** | Métricas finales (Sharpe, MaxDD, ratio, risk parity) | `backtesting` + `portfolio` |

---

## 1. Cargar datos históricos

```python
import pandas as pd
import numpy as np
import requests

def get_price_history(symbols, start_date, end_date, source="yahoo"):
    """
    Traer historial de precios para múltiples activos.
    
    Args:
        symbols: list de tickers (ej ["GGAL", "LOMA", "MELI"])
        start_date: datetime
        end_date: datetime
        source: "yahoo" | "byma" | "bcra"
    
    Returns:
        DataFrame con OHLCV de todos los símbolos
    """
    prices = {}
    
    for sym in symbols:
        if source == "yahoo":
            # Usar yfinance o skill yahoo-finance
            import yfinance as yf
            df = yf.download(sym, start=start_date, end=end_date, progress=False)
        
        elif source == "byma":
            # Llamar skill byma
            # py scripts/fetch_byma.py historical GGAL --from 2024-01-01 --to 2024-12-31
            pass
        
        prices[sym] = df["Adj Close"] if source == "yahoo" else df["Close"]
    
    # DataFrame unificado
    prices_df = pd.concat(prices, axis=1)
    prices_df.columns = symbols
    prices_df = prices_df.dropna()
    
    return prices_df


def calc_returns(prices_df):
    """Convertir precios → retornos logarítmicos"""
    returns = np.log(prices_df / prices_df.shift(1)).dropna()
    return returns

# Ejemplo
from datetime import datetime, timedelta
end = datetime.now()
start = end - timedelta(days=365)

prices = get_price_history(["GGAL", "LOMA", "MELI"], start, end, source="yahoo")
returns = calc_returns(prices)
print(returns.describe())
```

---

## 2. Diseñar estrategia

### Template: SMA Crossover + Momentum

```python
def design_strategy_sma_momentum(returns_df, prices_df):
    """
    Estrategia: Entrar si SMA(50) > SMA(200) + RSI > 50
    Salir si SMA(50) < SMA(200) o RSI < 30
    """
    strategy = {
        "name": "SMA-Momentum",
        "assets": returns_df.columns.tolist(),
        "indicators": [
            {"type": "sma", "fast": 50, "slow": 200},
            {"type": "rsi", "period": 14, "overbought": 70, "oversold": 30}
        ],
        "entry_logic": "sma_cross > 0 and rsi > 50",
        "exit_logic": "sma_cross < 0 or rsi < 30",
        "position_size": "equal_weight",  # igual peso a todos los activos
        "rebalance_freq": "monthly"
    }
    return strategy


def design_strategy_value(returns_df):
    """
    Estrategia: Fundamentals-based (value investing)
    Entrar en activos con P/E bajo + dividend yield alto
    """
    strategy = {
        "name": "Value-Dividend",
        "assets": returns_df.columns.tolist(),
        "filters": [
            {"metric": "pe_ratio", "condition": "<", "value": 10},
            {"metric": "dividend_yield", "condition": ">", "value": 0.03}
        ],
        "position_size": "inverse_volatility",  # menor vol → mayor peso
        "rebalance_freq": "quarterly"
    }
    return strategy

# Diseñar
strat = design_strategy_sma_momentum(returns, prices)
print(f"Estrategia: {strat['name']}")
print(f"Activos: {', '.join(strat['assets'])}")
```

---

## 3. Optimizar composición

```python
# Importar functions del skill portfolio
from portfolio import portfolio as pfm

def optimize_weights(returns_df, strategy_type="markowitz", constraints=None):
    """
    Calcular pesos óptimos usando:
    - "markowitz" → max Sharpe ratio
    - "black_litterman" → incorporate market views
    - "hrp" → hierarchical risk parity
    - "equal_weight" → 1/N naive
    """
    
    if strategy_type == "markowitz":
        # Max Sharpe via scipy.optimize
        mean_ret = returns_df.mean() * 252
        cov_mat = returns_df.cov() * 252
        
        weights = pfm.max_sharpe_optim(
            mean_ret=mean_ret,
            cov=cov_mat,
            rf_rate=0.05
        )
    
    elif strategy_type == "black_litterman":
        # BL: prior CAPM + investor views
        mean_ret = returns_df.mean() * 252
        cov_mat = returns_df.cov() * 252
        
        # Simulación: views =  [GGAL +10%, LOMA -5%]
        views = {
            "GGAL": 0.10,
            "LOMA": -0.05
        }
        confidences = [0.3, 0.5]  # 0-1 confidence en cada view
        
        weights = pfm.bl_portfolio(
            mean_ret=mean_ret,
            cov=cov_mat,
            views=views,
            confidences=confidences,
            rf_rate=0.05
        )
    
    elif strategy_type == "hrp":
        # Hierarchical risk parity
        cov_mat = returns_df.cov()
        weights = pfm.hrp_portfolio(cov=cov_mat)
    
    elif strategy_type == "equal_weight":
        # Naive: 1/N
        n = len(returns_df.columns)
        weights = np.ones(n) / n
    
    return dict(zip(returns_df.columns, weights))


# Optimizar
weights_markowitz = optimize_weights(returns, strategy_type="markowitz")
print("Pesos optimizados (Markowitz):")
for asset, w in weights_markowitz.items():
    print(f"  {asset}: {w*100:.1f}%")

# Comparar vs BL
weights_bl = optimize_weights(returns, strategy_type="black_litterman")
print("\nPesos optimizados (Black-Litterman):")
for asset, w in weights_bl.items():
    print(f"  {asset}: {w*100:.1f}%")
```

---

## 4. Backtestear estrategia optimizada

```python
from backtesting import backtesting as bt

def backtest_optimized_strategy(prices_df, returns_df, strategy_config, weights):
    """
    Correr backtest con pesos fijos optimizados.
    """
    # Generar señales según estrategia
    signals = {}
    
    if strategy_config["name"] == "SMA-Momentum":
        sma_fast = prices_df.rolling(50).mean()
        sma_slow = prices_df.rolling(200).mean()
        
        for asset in prices_df.columns:
            # Señal: 1 si SMA_fast > SMA_slow, 0 en otro caso
            signals[asset] = (sma_fast[asset] > sma_slow[asset]).astype(int)
    
    # Aplicar pesos
    portfolio_positions = {}
    for asset, weight in weights.items():
        portfolio_positions[asset] = signals.get(asset, np.ones(len(prices_df))) * weight
    
    # Combinar en 1 serie de P&L
    pnl_df = (returns_df * pd.DataFrame(portfolio_positions)).sum(axis=1)
    
    # Correr ratios
    cumulative_ret = (1 + pnl_df).cumprod()
    
    # Usar skill backtesting
    metrics = bt.compute_all(pnl_df.values)
    
    return {
        "cumulative_returns": cumulative_ret,
        "daily_pnl": pnl_df,
        "metrics": metrics
    }


# Backtestear
result = backtest_optimized_strategy(prices, returns, strat, weights_markowitz)

print("\n=== RESULTADOS ===")
print(f"Retorno acumulado: {(result['cumulative_returns'].iloc[-1] - 1)*100:.2f}%")
print(f"Sharpe Ratio: {result['metrics']['sharpe']:.2f}")
print(f"Max Drawdown: {result['metrics']['max_dd']*100:.2f}%")
print(f"Sortino Ratio: {result['metrics']['sortino']:.2f}")
print(f"Calmar Ratio: {result['metrics']['calmar']:.2f}")
print(f"Win Rate: {result['metrics']['win_rate']*100:.1f}%")
```

---

## 5. Comparación: Optimizado vs Naive

```python
def compare_strategies(prices_df, returns_df, weights_opt, weights_equal):
    """Comparar performance de pesos optimizados vs equal-weight"""
    
    # Pesos optimizados
    pnl_opt = (returns_df * pd.DataFrame(
        {asset: [weights_opt[asset]]*len(returns_df) for asset in returns_df.columns}
    )).sum(axis=1)
    
    # Equal weight
    pnl_equal = (returns_df * (1 / len(returns_df.columns))).sum(axis=1)
    
    # Comparar
    cumulative_opt = (1 + pnl_opt).cumprod()
    cumulative_equal = (1 + pnl_equal).cumprod()
    
    comparison = pd.DataFrame({
        "Optimized": cumulative_opt,
        "Equal-Weight": cumulative_equal
    })
    
    # Plot
    comparison.plot(figsize=(12, 6), title="Backtesting: Optimized vs Equal-Weight")
    
    return {
        "optimized": {
            "total_return": (cumulative_opt.iloc[-1] - 1)*100,
            "sharpe": bt.sharpe_ratio(pnl_opt.values),
            "max_dd": bt.max_drawdown(pnl_opt.values)*100
        },
        "equal_weight": {
            "total_return": (cumulative_equal.iloc[-1] - 1)*100,
            "sharpe": bt.sharpe_ratio(pnl_equal.values),
            "max_dd": bt.max_drawdown(pnl_equal.values)*100
        }
    }

stats = compare_strategies(prices, returns, weights_markowitz, 
                           {a: 1/len(returns.columns) for a in returns.columns})

print("\nOPTIMIZED:")
for metric, value in stats["optimized"].items():
    print(f"  {metric}: {value:.2f}")

print("\nEQUAL-WEIGHT:")
for metric, value in stats["equal_weight"].items():
    print(f"  {metric}: {value:.2f}")

print(f"\nOutperformance: {stats['optimized']['total_return'] - stats['equal_weight']['total_return']:.2f} pp")
```

---

## 6. Risk Attribution (Risk Parity)

```python
def risk_contribution(weights, cov_matrix):
    """
    Calcular cuánto riesgo contribuye cada activo.
    Risk Contribution = weight * (Σ * weights) / std(portfolio)
    """
    portfolio_std = np.sqrt(weights @ cov_matrix @ weights.T)
    marginal_contrib = cov_matrix @ weights.T
    risk_contrib = (weights * marginal_contrib) / portfolio_std
    
    return risk_contrib

# Ejemplo
cov_mat = returns.cov() * 252
weights_arr = np.array(list(weights_markowitz.values()))
rc = risk_contribution(weights_arr, cov_mat)

print("\nRisk Contribution:")
for asset, contribution in zip(returns.columns, rc):
    print(f"  {asset}: {contribution*100:.1f}%")

# Si Risk Contribution ≈ Equal → buen balance
# Si alguno >> → concentración de riesgo
```

---

## 7. Report completo

```python
def generate_report(prices_df, returns_df, strategy_config, weights, result):
    """Generar reporte ejecutivo"""
    
    report = f"""
    ╔═══════════════════════════════════════════════════════╗
    ║          BACKTESTING REPORT: {strategy_config['name']}         ║
    ╚═══════════════════════════════════════════════════════╝
    
    📊 ESTRATEGIA
    ─────────────────────────────────────────────────────────
    Nombre: {strategy_config['name']}
    Activos: {', '.join(strategy_config['assets'])}
    Período: {prices_df.index[0].strftime('%Y-%m-%d')} → {prices_df.index[-1].strftime('%Y-%m-%d')}
    
    ⚖️ COMPOSICIÓN ÓPTIMA
    ─────────────────────────────────────────────────────────
    """
    
    for asset, weight in weights.items():
        report += f"    {asset:8s}: {weight*100:6.2f}%\n"
    
    metrics = result["metrics"]
    report += f"""
    📈 PERFORMANCE
    ─────────────────────────────────────────────────────────
    Retorno Total:       {(result['cumulative_returns'].iloc[-1]-1)*100:7.2f}%
    Retorno Anualizado:  {metrics.get('annual_return', 0)*100:7.2f}%
    Volatilidad Anual:   {metrics.get('annual_vol', 0)*100:7.2f}%
    
    Sharpe Ratio:        {metrics['sharpe']:7.2f}
    Sortino Ratio:       {metrics.get('sortino', 0):7.2f}
    Calmar Ratio:        {metrics.get('calmar', 0):7.2f}
    
    Max Drawdown:        {metrics['max_dd']*100:7.2f}%
    Drawdown Duration:   {metrics.get('dd_days', 0):.0f} días
    
    Win Rate:            {metrics.get('win_rate', 0)*100:7.2f}%
    Profit Factor:       {metrics.get('profit_factor', 0):7.2f}
    
    VaR (95%):           {metrics.get('var_95', 0)*100:7.2f}%
    CVaR (95%):          {metrics.get('cvar_95', 0)*100:7.2f}%
    """
    
    print(report)

# Generar
generate_report(prices, returns, strat, weights_markowitz, result)
```

---

## Referencias

Ver skills hermanas:
- [`skills/backtesting`](https://github.com/gauss314/skills/tree/main/skills/backtesting)
- [`skills/portfolio`](https://github.com/gauss314/skills/tree/main/skills/portfolio)

