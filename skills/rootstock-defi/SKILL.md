---
name: rootstock-defi
description: "Rootstock DeFi: interacción con dApps (AMMs, lending, bridges). Swaps en Sovryn/Uniswap, yield farms, pool liquidity, cross-chain bridges (RIF <-> RSK <-> ETH). Web3.py + Rootstock RPC."
license: MIT
metadata:
  category: defi, crypto, rootstock, web3
  language: es
  source: https://rootstock.io/
---

# Rootstock DeFi — Interacción con Aplicaciones Descentralizadas

Skill para operar en el ecosistema DeFi de **Rootstock (RSK)** — red Bitcoin sidechain con contabilidad inteligente.

## Características principales

- **AMMs:** Sovryn (DLLR, SOV), Uniswap v2 compatible
- **Lending:** Sovryn dApp (borrow DLLR against BTC collateral)
- **Yield Farms:** Sovryn farms, LP rewards
- **Bridges:** RIF Bridge (RIF ↔ RSK), cBridge (ETH → RSK), Stargate (stablecoins cross-chain)
- **Wallets:** MetaMask (RSK mainnet), hardware wallets vía WalletConnect
- **Pricing:** Swap quotes, historical prices via Sovryn API

---

## Network Params

| Parámetro | Valor |
|-----------|-------|
| **Chain ID** | 30 |
| **RPC URL** | `https://public-node.rsk.co` |
| **Explorer** | https://explorer.rsk.co |
| **Token nativo** | RBTC (pegged 1:1 con BTC) |
| **Stablecoins** | DLLR (dollar), DOC (deprecated), aUSDC (bridged) |

---

## Librerías

```bash
pip install web3 eth-account eth-keys web3-middleware-cache
```

---

## 1. Conexión básica

```python
from web3 import Web3

# Conectar a Rootstock mainnet
w3 = Web3(Web3.HTTPProvider("https://public-node.rsk.co"))
print(w3.is_connected())  # True
print(w3.eth.block_number)
```

---

## 2. Swaps en Sovryn (AMM)

Sovryn es el exchange descentralizado principal de RSK.

### a) Obtener ruta de swap

```python
# ABI mínimo de Sovryn SwapNetwork
SOVRYN_SWAP_NETWORK = "0x98aCEb963a92981edf9B40CaD82cDA53EB11ef0F"

swap_abi = """[
  {"inputs": [{"name": "sourceToken", "type": "address"}, 
              {"name": "destToken", "type": "address"},
              {"name": "sourceAmount", "type": "uint256"}],
   "name": "getConversionPathAndRates",
   "outputs": [{"name": "path", "type": "address[]"},
               {"name": "rates", "type": "uint256[]"}],
   "type": "function", "stateMutability": "view"}
]"""

swap_contract = w3.eth.contract(address=SOVRYN_SWAP_NETWORK, abi=swap_abi)

# Swap: RBTC → DLLR (10 RBTC)
RBTC = "0x0000000000000000000000000000000000000000"  # native
DLLR = "0x99605fa22ce4438b18b4d7e201e4da67a39a9a7e"
amount_in = w3.to_wei(10, "ether")

path, rates = swap_contract.functions.getConversionPathAndRates(
    RBTC, DLLR, amount_in
).call()

print(f"Path: {' → '.join([p[:6] for p in path])}")
print(f"Expected output: {w3.from_wei(rates[-1], 'ether')} DLLR")
```

### b) Ejecutar swap

```python
from eth_account import Account
import json

# Cargar wallet privada (NUNCA harcodear en producción)
private_key = "0x..."  # usar Web3.keccak(text=password) o vault
account = Account.from_key(private_key)

# Preparar tx
swap_function = swap_contract.functions.convertByPath(
    path, amount_in, 1  # minReturnAmount = 1 (sin slippage control)
)

tx_dict = swap_function.build_transaction({
    "from": account.address,
    "nonce": w3.eth.get_transaction_count(account.address),
    "gas": 300000,
    "gasPrice": w3.eth.gas_price,
    "value": amount_in if path[0] == RBTC else 0
})

# Firmar + enviar
signed = account.sign_transaction(tx_dict)
tx_hash = w3.eth.send_raw_transaction(signed.rawTransaction)
print(f"Tx: {tx_hash.hex()}")

# Esperar confirmación
receipt = w3.eth.wait_for_transaction_receipt(tx_hash, timeout=120)
print(f"Status: {receipt['status']}")
```

---

## 3. Lending en Sovryn (borrow DLLR)

```python
# Sovryn iTokens (bDLLR, bSOV, etc.)
BDLLR = "0xb6b575C3393a8feeDF60b641210149EA7DBA3CeA6"  # borrow token
BDLLR_ABI = """[
  {"inputs": [{"name": "borrowAmount", "type": "uint256"}],
   "name": "borrow", "outputs": [{"name": "", "type": "uint256"}],
   "type": "function", "stateMutability": "nonpayable"},
  {"inputs": [{"name": "repayAmount", "type": "uint256"}],
   "name": "repayBorrow", "outputs": [{"name": "", "type": "uint256"}],
   "type": "function", "stateMutability": "nonpayable"},
  {"inputs": [{"name": "user", "type": "address"}],
   "name": "borrowBalanceCurrent", "outputs": [{"name": "", "type": "uint256"}],
   "type": "function", "stateMutability": "nonpayable"}
]"""

bdllr = w3.eth.contract(address=BDLLR, abi=json.loads(BDLLR_ABI))

# Verificar saldo de deuda
borrow_balance = bdllr.functions.borrowBalanceCurrent(account.address).call()
print(f"Deuda actual: {w3.from_wei(borrow_balance, 'ether')} DLLR")

# Pedir prestado 100 DLLR (requiere collateral BTC)
borrow_amount = w3.to_wei(100, "ether")
borrow_tx = bdllr.functions.borrow(borrow_amount).build_transaction({
    "from": account.address,
    "nonce": w3.eth.get_transaction_count(account.address),
    "gas": 200000,
    "gasPrice": w3.eth.gas_price
})

signed = account.sign_transaction(borrow_tx)
tx_hash = w3.eth.send_raw_transaction(signed.rawTransaction)
print(f"Borrow tx: {tx_hash.hex()}")
```

---

## 4. Pools de liquidez (LP)

```python
# Sovryn LiquidityPool (V2 compatible)
LP_TOKEN = "0x..."  # address del pool RBTC-DLLR
LP_ABI = """[
  {"inputs": [{"name": "amountA", "type": "uint256"},
              {"name": "amountB", "type": "uint256"}],
   "name": "addLiquidity", "outputs": [{"name": "", "type": "uint256"}],
   "type": "function", "stateMutability": "nonpayable"},
  {"inputs": [{"name": "liquidity", "type": "uint256"}],
   "name": "removeLiquidity", "outputs": [{"name": "amountA", "type": "uint256"},
                                           {"name": "amountB", "type": "uint256"}],
   "type": "function", "stateMutability": "nonpayable"},
  {"inputs": [{"name": "account", "type": "address"}],
   "name": "balanceOf", "outputs": [{"name": "", "type": "uint256"}],
   "type": "function", "stateMutability": "view"}
]"""

lp = w3.eth.contract(address=LP_TOKEN, abi=json.loads(LP_ABI))

# Ver saldo de LP
balance = lp.functions.balanceOf(account.address).call()
print(f"LP tokens: {w3.from_wei(balance, 'ether')}")

# Providencia de liquidez: 5 RBTC + equiv DLLR
add_liq_tx = lp.functions.addLiquidity(
    w3.to_wei(5, "ether"),  # RBTC
    w3.to_wei(50000, "ether")  # DLLR (quote approx)
).build_transaction({
    "from": account.address,
    "nonce": w3.eth.get_transaction_count(account.address),
    "gas": 250000,
    "gasPrice": w3.eth.gas_price
})

signed = account.sign_transaction(add_liq_tx)
tx_hash = w3.eth.send_raw_transaction(signed.rawTransaction)
print(f"Add LP tx: {tx_hash.hex()}")
```

---

## 5. Bridges (cross-chain)

### cBridge (Celer Network)

```python
# Bridging ETH tokens a Rootstock via cBridge
CBRIDGE_API = "https://cbridge-prod2-api.celer.app"

# Obtener info de token bridgeable
r = requests.get(f"{CBRIDGE_API}/v1/getTokens")
tokens = r.json()["tokens"]

# ej: USDC (6 decimals)
usdc_bridges = [t for t in tokens if t["token"]["symbol"] == "USDC"]
for bridge in usdc_bridges:
    if bridge["srcChainId"] == 1 and bridge["dstChainId"] == 30:  # ETH → RSK
        print(f"Bridge {bridge['token']['symbol']}: min={bridge['minSendingAmount']}, max={bridge['maxSendingAmount']}")

# Tx es standard ERC-20 approve + bridge contract call
```

### RIF Bridge (native para RIF token)

```python
# RIF Bridge: RIF en Ethereum ↔ Rootstock
RIF_BRIDGE = "0x..."  # Ethereum-side bridge contract

rif_bridge_abi = """[
  {"inputs": [{"name": "token", "type": "address"},
              {"name": "to", "type": "address"},
              {"name": "amount", "type": "uint256"}],
   "name": "receiveTokens", "outputs": [],
   "type": "function", "stateMutability": "nonpayable"}
]"""

# Bridging 1000 RIF desde ETH a RSK
bridge_tx = w3_eth.eth.contract(address=RIF_BRIDGE, abi=json.loads(rif_bridge_abi))
bridge_tx_dict = bridge_tx.functions.receiveTokens(
    rif_token_eth,
    account.address,  # recipient en RSK
    w3_eth.to_wei(1000, "ether")
).build_transaction({...})
```

---

## 6. Monitoreo de posiciones

```python
def get_portfolio(w3, account_addr):
    """Resumen de posiciones en Rootstock"""
    # RBTC nativo
    rbtc_balance = w3.eth.get_balance(account_addr)
    
    # Tokens ERC-20 (DLLR, SOV, etc.)
    erc20_abi = """[{"inputs": [{"name": "account", "type": "address"}],
                     "name": "balanceOf", "outputs": [{"name": "", "type": "uint256"}],
                     "type": "function", "stateMutability": "view"}]"""
    
    tokens = {
        "RBTC": "0x0000000000000000000000000000000000000000",
        "DLLR": "0x99605fa22ce4438b18b4d7e201e4da67a39a9a7e",
        "SOV": "0xefc78fc7d48b64958315949279ba181c2114abbd",
    }
    
    portfolio = {"RBTC": w3.from_wei(rbtc_balance, "ether")}
    for symbol, addr in list(tokens.items())[1:]:
        contract = w3.eth.contract(address=addr, abi=json.loads(erc20_abi))
        balance = contract.functions.balanceOf(account_addr).call()
        portfolio[symbol] = w3.from_wei(balance, "ether")
    
    return portfolio

print(get_portfolio(w3, account.address))
# {'RBTC': 10.5, 'DLLR': 50000, 'SOV': 1200.5}
```

---

## Referencias

- [Rootstock Docs](https://docs.rootstock.io/)
- [Sovryn dApp](https://app.sovryn.app/)
- [Web3.py Docs](https://web3py.readthedocs.io/)
- [RSK Smart Contracts](https://github.com/rsksmart)

