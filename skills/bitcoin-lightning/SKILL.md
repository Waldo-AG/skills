---
name: bitcoin-lightning
description: "Bitcoin Lightning Network: routing de pagos, gestión de canales, estimación de fees, liquidez, fallback on-chain. LND gRPC client, REST API, channel forecasting."
license: MIT
metadata:
  category: bitcoin, lightning, payments, btc-layer2
  language: es
  source: https://lightning.engineering/
---

# Bitcoin Lightning Network — Pagos rápidos en Bitcoin

Skill para interactuar con nodos Lightning (LND principalmente) y operar el protocolo de layer 2 de Bitcoin.

---

## Network Info

| Concepto | Valor |
|----------|-------|
| **Confirmaciones mínimas canal** | 3 bloques |
| **Fee on-chain típico** | 1-100 sat/vB (variable) |
| **Capacidad máxima canal** | 16.777.215 sats (~0.167 BTC) |
| **HTLCs máximos por canal** | 483 |
| **Timeout mínimo ruta** | 144 bloques (~1 día) |

---

## 1. Conexión a LND

### a) Instalación

```bash
# Descargar LND binario (macOS M1/Intel, Linux)
wget https://github.com/lightningnetwork/lnd/releases/download/v0.17.0/lnd-darwin-arm64-v0.17.0.tar.gz
tar xzf lnd-darwin-arm64-v0.17.0.tar.gz
# O con Homebrew
brew install lnd
```

### b) Configurar LND (bitcoind + LND)

```ini
# ~/.lnd/lnd.conf (mainnet)
[Application Options]
datadir=~/.lnd
tlscertpath=~/.lnd/tls.cert
tlskeypath=~/.lnd/tls.key
adminmacaroonpath=~/.lnd/data/chain/bitcoin/mainnet/admin.macaroon
readonlymacaroonpath=~/.lnd/data/chain/bitcoin/mainnet/readonly.macaroon
rpclisten=0.0.0.0:10009

[Bitcoin]
bitcoin.active=1
bitcoin.mainnet=1
bitcoin.node=bitcoind

[bitcoind]
bitcoind.rpchost=127.0.0.1:8332
bitcoind.rpcuser=bitcoin
bitcoind.rpcpass=password
```

### c) Iniciar LND

```bash
lnd --lnddir ~/.lnd
```

### d) Crear billetera (primera vez)

```bash
lncli create
# → Introducir contraseña + seed recovery 24 palabras
```

---

## 2. REST API (recomendado)

Base URL: `https://localhost:8080`  
Requiere: `macaroon` (auth token) + certificado TLS.

```python
import requests
import json
from pathlib import Path

# Cargar macaroon y cert
macaroon_path = Path.home() / ".lnd/data/chain/bitcoin/mainnet/admin.macaroon"
cert_path = Path.home() / ".lnd/tls.cert"

# Leer macaroon (hex encoding)
with open(macaroon_path, "rb") as f:
    macaroon = f.read().hex()

# Headers
headers = {
    "Grpc-Metadata-macaroon": macaroon,
    "Content-Type": "application/json"
}

base_url = "https://localhost:8080"
```

---

## 3. Gestión de Nodo

### Información del nodo

```python
r = requests.get(
    f"{base_url}/v1/getinfo",
    headers=headers,
    verify=cert_path
)
info = r.json()
print(f"Alias: {info['alias']}")
print(f"Pubkey: {info['identity_pubkey']}")
print(f"Canales activos: {info['num_active_channels']}")
print(f"Peers: {info['num_peers']}")
print(f"Altura cadena: {info['block_height']}")
print(f"Sincronizado: {info['synced_to_chain']}")
```

### Balance de billetera

```python
# On-chain balance
r = requests.get(
    f"{base_url}/v1/balance/blockchain",
    headers=headers,
    verify=cert_path
)
on_chain = r.json()
print(f"Spendable: {on_chain['confirmed_balance']} sats")
print(f"Pendiente: {on_chain['unconfirmed_balance']} sats")

# Lightning channel balance (local + remote)
r = requests.get(
    f"{base_url}/v1/balance/channels",
    headers=headers,
    verify=cert_path
)
channels_balance = r.json()
print(f"Local (enviable): {channels_balance['local_balance']['sat']} sats")
print(f"Remote (recibible): {channels_balance['remote_balance']['sat']} sats")
print(f"Pendiente apertura: {channels_balance['pending_open_balance']['sat']} sats")
```

---

## 4. Gestión de Canales

### Abrir canal

```python
# Conectar peer
peer_pubkey = "0249d0ffc769c2bf03d2d92b8d0..."
peer_host = "node.example.com:9735"

connect_payload = {
    "addr": {
        "pubkey": peer_pubkey,
        "host": peer_host
    }
}

requests.post(
    f"{base_url}/v1/peers",
    headers=headers,
    json=connect_payload,
    verify=cert_path
)

# Abrir canal
open_payload = {
    "node_pubkey_string": peer_pubkey,
    "local_funding_amount": "1000000",  # 0.01 BTC = 1M sats
    "push_sat": "500000",  # Pre-cargar 500k sats remote side (opcional)
    "private": False,
    "spend_unconfirmed": True
}

r = requests.post(
    f"{base_url}/v1/channels",
    headers=headers,
    json=open_payload,
    verify=cert_path
)

if r.status_code == 200:
    response = r.json()
    print(f"Tx apertura: {response['funding_txid_str']}")
    print(f"Output idx: {response['output_index']}")
else:
    print(f"Error: {r.status_code} {r.text}")
```

### Listar canales

```python
r = requests.get(
    f"{base_url}/v1/channels",
    headers=headers,
    verify=cert_path
)
channels = r.json()["channels"]

for ch in channels:
    print(f"Peer: {ch['remote_pubkey'][:16]}...")
    print(f"  Capacidad: {ch['capacity']} sats")
    print(f"  Local balance: {ch['local_balance']} sats")
    print(f"  Remote balance: {ch['remote_balance']} sats")
    print(f"  HTLCs activos: {len(ch['active_htlcs'])}")
    print()
```

### Cerrar canal

```python
# Cooperative close (normal)
close_payload = {
    "channel_point": "txid:output_idx",  # ej: "abc123:0"
    "force": False
}

r = requests.delete(
    f"{base_url}/v1/channels/{close_payload['channel_point']}",
    headers=headers,
    json=close_payload,
    verify=cert_path
)

# Force close (si peer desconectado/malicioso)
close_payload["force"] = True
r = requests.delete(...)
```

---

## 5. Pagos (Invoices + Payments)

### Crear invoice

```python
invoice_payload = {
    "value_msat": 10000,  # 10 satoshis (en millisats)
    "memo": "Pago por señal",
    "expiry": 3600,  # 1 hora
    "is_amp": False  # AMP (Async Multi-Part) - False = invoice normal
}

r = requests.post(
    f"{base_url}/v1/invoices",
    headers=headers,
    json=invoice_payload,
    verify=cert_path
)

invoice = r.json()
print(f"Payment request: {invoice['payment_request']}")
print(f"Hash: {invoice['r_hash']}")
print(f"Expira: {invoice['expiry']} segundos")
```

### Pagar invoice

```python
pay_payload = {
    "payment_request": "lnbc...",  # invoice string
    "amt_msat": 0,  # 0 = usar amount de invoice
    "timeout_seconds": 60,
    "allow_self_payment": False,
    "max_fee_msat": 1000  # máximo fee aceptable
}

r = requests.post(
    f"{base_url}/v1/channels/transactions",
    headers=headers,
    json=pay_payload,
    verify=cert_path
)

if r.status_code == 200:
    payment = r.json()
    print(f"Preimage: {payment['payment_preimage']}")
    print(f"Fee pagado: {payment['payment_route']['total_fees_msat']} msats")
    print(f"Hops: {len(payment['payment_route']['hops'])}")
else:
    print(f"Pago fallido: {r.text}")
```

### Listar invoices

```python
r = requests.get(
    f"{base_url}/v1/invoices?include_settle_index=true",
    headers=headers,
    verify=cert_path
)
invoices = r.json()["invoices"]

for inv in invoices:
    print(f"Hash: {inv['r_hash']}")
    print(f"  Monto: {inv['value_msat']} msats")
    print(f"  Estado: {'Settled' if inv['settled'] else 'Pendiente'}")
    if inv["settled"]:
        print(f"  Settle date: {inv['settle_date']}")
```

---

## 6. Enrutamiento y Tarifas

### Estimar fee para ruta

```python
route_payload = {
    "pub_key": dest_pubkey,
    "amt_sat": 100000,  # monto a enviar
    "final_cltv_delta": 40  # timeout relativo final
}

r = requests.get(
    f"{base_url}/v1/graph/routes/{dest_pubkey}/{100000}",
    headers=headers,
    verify=cert_path
)

if r.status_code == 200:
    routes = r.json()["routes"]
    if routes:
        best = routes[0]
        print(f"Ruta encontrada: {len(best['hops'])} hops")
        print(f"Fee total: {best['total_fees_msat']} msats")
        print(f"Tiempo bloqueo: {best['total_time_lock']} bloques")
else:
    print("Sin ruta disponible (liquidez insuficiente)")
```

### Info del nodo en red

```python
r = requests.get(
    f"{base_url}/v1/graph/node/{pubkey}",
    headers=headers,
    verify=cert_path
)

node = r.json()["node"]
print(f"Alias: {node['alias']}")
print(f"Color: {node['color']}")
print(f"Dirección: {node.get('addresses', [{}])[0].get('addr')}")
print(f"Canales actuales: {len(r.json()['channels'])}")
```

---

## 7. Monitoreo de Transactions

### Suscribirse a eventos (invoice settled, payment completed)

```python
# Via gRPC stream (más eficiente)
import grpc
from lnrpc import lightning_pb2_grpc

channel = grpc.secure_channel(
    "localhost:10009",
    grpc.ssl_channel_credentials(
        root_certificates=open(cert_path, "rb").read()
    ),
    options=[("grpc.max_receive_message_length", -1)]
)

stub = lightning_pb2_grpc.LightningStub(channel)

# Invoices
for invoice in stub.SubscribeInvoices(lightning_pb2.InvoiceSubscription()):
    if invoice.settled:
        print(f"✓ Invoice settled: {invoice.r_hash.hex()}")
        print(f"  Amount: {invoice.amt_paid_msat} msats")
        print(f"  Settle index: {invoice.settle_index}")
```

---

## 8. Utilidades: Decodificar Invoice

```python
def decode_invoice(payment_request):
    """Decodificar invoice Lightning para ver detalles"""
    r = requests.post(
        f"{base_url}/v1/payreq/{payment_request}",
        headers=headers,
        verify=cert_path
    )
    return r.json()

inv = decode_invoice("lnbc10u1p0...")
print(f"Destino: {inv['destination']}")
print(f"Monto: {inv['num_satoshis']} sats")
print(f"Timestamp: {inv['timestamp']}")
print(f"Expiry: {inv['expiry']} segundos")
print(f"Memo: {inv.get('description')}")
```

---

## Referencias

- [Lightning Network Specs (BOLT)](https://github.com/lightning/bolts)
- [LND API Docs](https://api.lightning.community/)
- [Lightning Labs](https://lightning.engineering/)
- [Submarine Swaps (atomic BTC ↔ LN)](https://docs.boltz.exchange/)

