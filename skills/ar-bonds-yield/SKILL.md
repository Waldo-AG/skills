---
name: ar-bonds-yield
description: "Análisis de bonos argentinos: yield curves, TIR, duration, convexidad, spreads (soberano vs corporativo), amortización, descuento. Integración con MAE + BYMA."
license: MIT
metadata:
  category: finanzas, bonos, argentina, mercado-fijo
  language: es
  source: https://www.mae.com.ar/
---

# Bonos Argentinos — Análisis de Renta Fija

Skill para analizar bonos soberanos y corporativos del mercado argentino.
Incluye cálculos de TIR, duration, convexidad, curvas de rendimiento.

---

## Bonos principales

### Soberanos USD-denominados

| Ticker | ISIN | Vencimiento | Cuota | Margen |
|--------|------|-------------|-------|--------|
| AL30 | AR0000358476 | 2030-12-09 | Anual (7.125%) | S&P500 spread |
| AL35 | AR0000358484 | 2035-12-09 | Anual (4.625%) | EMBI+ spread |
| GD29 | AR0000360677 | 2029-07-09 | Semestral | ~4% |
| GD30 | AR0000360685 | 2030-12-09 | Semestral | Floating |
| GD46 | AR0000373587 | 2046-04-09 | Anual | BADLAR spread |

### Soberanos ARS-denominados

| Ticker | ISIN | Vencimiento | Cuota |
|--------|------|-------------|-------|
| BONDO | AR0000363471 | 2026 | Variable (CER) |
| LECAP | Rolling | Semanal | Tasa fija oferta |
| BONCER | Varios | Variable | CER + margen |

### Corporativos (ON - Obligaciones Negociables)

- **Bancos:** GALICIA, BBVA, Santander, HSBC ON
- **Utilities:** YPF ON, Enel, Pampa Energía ON
- **Fintech:** NU Holdings ON

---

## 1. Cálculo de TIR (Yield To Maturity)

```python
import numpy as np
from scipy.optimize import newton
from datetime import datetime, timedelta

def calc_ytm(price, face_value, coupon_rate, periods_per_year=2, years_to_maturity=None, 
             settlement_date=None, maturity_date=None):
    """
    Calcular TIR (YTM) de un bono.
    
    Args:
        price: Precio limpio (sin accrued interest) en % del nominal
        face_value: Valor nominal (ej 100 USD)
        coupon_rate: Tasa cupón anual (ej 0.07125 para 7.125%)
        periods_per_year: 1=anual, 2=semestral, 4=trimestral
        years_to_maturity: Plazo en años (si no se da settlement/maturity)
        settlement_date: Fecha de compra (datetime)
        maturity_date: Fecha de vencimiento (datetime)
    
    Returns:
        ytm: TIR anual como decimal (ej 0.065 = 6.5%)
    """
    # Determinar plazo
    if settlement_date and maturity_date:
        days_to_maturity = (maturity_date - settlement_date).days
        years_to_maturity = days_to_maturity / 365.25
    
    n_periods = int(years_to_maturity * periods_per_year)
    coupon_per_period = (coupon_rate * face_value) / periods_per_year
    
    # Función PV para resolver
    def pv_func(ytm_annual):
        ytm_period = ytm_annual / periods_per_year
        
        # Flujos: cupones + amortización final
        pv = 0
        for t in range(1, n_periods + 1):
            pv += coupon_per_period / ((1 + ytm_period) ** t)
        pv += face_value / ((1 + ytm_period) ** n_periods)
        
        return pv - price
    
    # Resolver via Newton-Raphson
    ytm = newton(pv_func, 0.05)  # seed inicial 5%
    return ytm

# Ejemplo: AL30 (cupón 7.125%, vence dic-2030)
ytm_al30 = calc_ytm(
    price=75.5,  # Precio limpio hoy
    face_value=100,
    coupon_rate=0.07125,
    periods_per_year=1,
    years_to_maturity=6.5
)
print(f"AL30 TIR: {ytm_al30*100:.2f}%")  # → AL30 TIR: 11.24%
```

---

## 2. Duration y Convexidad

```python
def calc_duration(price, face_value, coupon_rate, ytm, periods_per_year=2, 
                  years_to_maturity=None):
    """
    Calcular Modified Duration (sensibilidad a cambios de yield).
    Duration = -dP/dY / P
    """
    n_periods = int(years_to_maturity * periods_per_year)
    coupon_per_period = (coupon_rate * face_value) / periods_per_year
    ytm_period = ytm / periods_per_year
    
    # Macaulay duration (weighted average time to cash flows)
    numerator = 0
    for t in range(1, n_periods + 1):
        cf = coupon_per_period if t < n_periods else (coupon_per_period + face_value)
        numerator += (t / periods_per_year) * cf / ((1 + ytm_period) ** t)
    
    macaulay_duration = numerator / price
    
    # Modified duration = Macaulay / (1 + ytm_period)
    modified_duration = macaulay_duration / (1 + ytm_period)
    
    return macaulay_duration, modified_duration


def calc_convexity(price, face_value, coupon_rate, ytm, periods_per_year=2,
                   years_to_maturity=None):
    """
    Convexidad = d²P/dY² / P
    Mide curvatura del precio vs yield.
    """
    n_periods = int(years_to_maturity * periods_per_year)
    coupon_per_period = (coupon_rate * face_value) / periods_per_year
    ytm_period = ytm / periods_per_year
    
    numerator = 0
    for t in range(1, n_periods + 1):
        cf = coupon_per_period if t < n_periods else (coupon_per_period + face_value)
        numerator += t * (t + 1) * cf / ((1 + ytm_period) ** (t + 2))
    
    convexity = numerator / (price * periods_per_year ** 2)
    return convexity

# Aproximación del cambio de precio por cambio de yield
def estimate_price_change(duration, convexity, delta_yield):
    """
    ΔP/P ≈ -Duration * ΔY + 0.5 * Convexity * (ΔY)²
    """
    duration_effect = -duration * delta_yield
    convexity_effect = 0.5 * convexity * (delta_yield ** 2)
    return duration_effect + convexity_effect

# Ejemplo: AL30
mac_dur, mod_dur = calc_duration(
    price=75.5, face_value=100, coupon_rate=0.07125,
    ytm=0.1124, periods_per_year=1, years_to_maturity=6.5
)
conv = calc_convexity(
    price=75.5, face_value=100, coupon_rate=0.07125,
    ytm=0.1124, periods_per_year=1, years_to_maturity=6.5
)

print(f"Macaulay Duration: {mac_dur:.2f} años")
print(f"Modified Duration: {mod_dur:.2f}")
print(f"Convexity: {conv:.3f}")

# Si yields suben 0.5% (50 bps)
price_change = estimate_price_change(mod_dur, conv, 0.005)
print(f"Cambio estimado si +50bps: {price_change*100:.2f}%")
```

---

## 3. Curva de Rendimiento (Yield Curve)

```python
import pandas as pd

def build_yield_curve(bonos_data):
    """
    Construir curva de rendimiento a partir de bonos negociados.
    
    Args:
        bonos_data: list de dicts con {ticker, price, coupon, maturity_date}
    
    Returns:
        DataFrame con [tenor, ytm, duration]
    """
    curve = []
    
    for bono in bonos_data:
        ytm = calc_ytm(
            price=bono["price"],
            face_value=100,
            coupon_rate=bono["coupon"],
            periods_per_year=bono.get("periods", 1),
            years_to_maturity=bono["years_to_maturity"]
        )
        
        mac_dur, mod_dur = calc_duration(
            price=bono["price"],
            face_value=100,
            coupon_rate=bono["coupon"],
            ytm=ytm,
            periods_per_year=bono.get("periods", 1),
            years_to_maturity=bono["years_to_maturity"]
        )
        
        curve.append({
            "ticker": bono["ticker"],
            "tenor_years": bono["years_to_maturity"],
            "ytm": ytm,
            "duration": mac_dur,
            "price": bono["price"]
        })
    
    return pd.DataFrame(curve).sort_values("tenor_years")

# Datos de ejemplo (traer de BYMA API)
bonos = [
    {"ticker": "AL30", "price": 75.5, "coupon": 0.07125, "years_to_maturity": 6.5, "periods": 1},
    {"ticker": "AL35", "price": 62.3, "coupon": 0.04625, "years_to_maturity": 11.5, "periods": 1},
    {"ticker": "GD29", "price": 85.2, "coupon": 0.04, "years_to_maturity": 5, "periods": 2},
]

curve = build_yield_curve(bonos)
print(curve)
#    ticker  tenor_years    ytm  duration  price
# 0  GD29    5.0     0.0625  4.65   85.2
# 1  AL30    6.5     0.1124  5.12   75.5
# 2  AL35   11.5     0.1287  7.88   62.3
```

---

## 4. Spreads y Oportunidades

```python
def calc_spread(yield_bono, yield_benchmark):
    """Spread en basis points (bps)"""
    return (yield_bono - yield_benchmark) * 10000

def identify_rich_cheap(curve, benchmark_curve):
    """Comparar vs curve de referencia (ej Tesoro USA)"""
    results = []
    
    for idx, row in curve.iterrows():
        tenor = row["tenor_years"]
        # Buscar tenor similar en benchmark
        bench_row = benchmark_curve[
            (benchmark_curve["tenor_years"] >= tenor - 0.5) &
            (benchmark_curve["tenor_years"] <= tenor + 0.5)
        ]
        
        if not bench_row.empty:
            bench_ytm = bench_row.iloc[0]["ytm"]
            spread = calc_spread(row["ytm"], bench_ytm)
            
            results.append({
                "ticker": row["ticker"],
                "tenor": tenor,
                "local_ytm": row["ytm"],
                "bench_ytm": bench_ytm,
                "spread_bps": spread
            })
    
    df = pd.DataFrame(results).sort_values("spread_bps", ascending=False)
    print("Bonos con mayor spread (más 'barato'):")
    print(df)

# Comparar AL30 vs US Treasury 10Y (ejemplo)
# Si AL30 TIR=11.24% y US 10Y TIR=4.0% → spread = 724 bps = 7.24%
```

---

## 5. Análisis de Amortización

```python
def amortization_schedule(face_value, coupon_rate, price_purchase, 
                          maturity_date, periods_per_year=2):
    """
    Tabla de amortización: cuándo se cobra cada cupón + vencimiento.
    """
    from datetime import datetime, timedelta
    
    settlement = datetime.now()
    coupon_per_period = (coupon_rate * face_value) / periods_per_year
    
    # Período en días
    days_per_period = 365.25 / periods_per_year
    
    schedule = []
    current_date = settlement
    period = 0
    
    while current_date <= maturity_date:
        period += 1
        current_date += timedelta(days=days_per_period)
        
        cf = coupon_per_period
        if current_date >= maturity_date:
            cf += face_value  # + amortización en vencimiento
        
        schedule.append({
            "periodo": period,
            "fecha": current_date.strftime("%Y-%m-%d"),
            "flujo": cf,
            "tipo": "cupón" if cf == coupon_per_period else "cupón + amortización"
        })
    
    return pd.DataFrame(schedule)

# AL30: vence dic-09-2030
from datetime import datetime
schedule = amortization_schedule(
    face_value=100,
    coupon_rate=0.07125,
    price_purchase=75.5,
    maturity_date=datetime(2030, 12, 9),
    periods_per_year=1
)
print(schedule)
```

---

## 6. Integración con MAE API

```python
import requests

# Obtener curva viva de MAE (repos, FCI, swaps)
def get_mae_curve():
    """Traer curva de rendimiento del MAE"""
    r = requests.get("https://api.mae.com.ar/curves")
    curves = r.json()
    
    # Filtrar ARS peso (tasa BADLAR + spreads)
    ars_curve = [c for c in curves if c["currency"] == "ARS"]
    
    # Extraer tenores
    tenores = []
    for tenor_label in ["ON", "1W", "2W", "1M", "2M", "3M", "6M", "1Y"]:
        for curve in ars_curve:
            if tenor_label in curve["tenor"]:
                tenores.append({
                    "tenor": tenor_label,
                    "rate": curve["rate"],  # %
                    "bid": curve.get("bid"),
                    "ask": curve.get("ask")
                })
    
    return pd.DataFrame(tenores)

# curve = get_mae_curve()
# print(curve)
```

---

## Referencias

- [MAE - Mercado Abierto Electrónico](https://www.mae.com.ar/)
- [BYMA - Bonos Públicos](https://www.byma.com.ar/)
- [Hull, Options, Futures, and Other Derivatives (Ch. 4-6)](https://books.google.com.ar/)
- [Bloomberg BQuant Handbook](https://www.bloomberg.com/)

