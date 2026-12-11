# CoreHiveAi Blockchain v1

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-williandev-orange)](https://ko-fi.com/williandev)

First version of the CoreHiveAi blockchain — a Proof-of-Work chain with
its own token (CHAI), Flask REST API, MongoDB storage, wallets, mining
and a developer interface.

---

## 🇬🇧 English

### Features

- **CHAI token** — 60M total supply, difficulty 4, 50 CHAI mining reward
- **PoW blockchain** — block/chain models with mining and validation
- **Flask REST API** — wallets, transactions, mining and chain endpoints
- **MongoDB storage** — wallets, transactions, blocks, miners, developers, compute tasks
- **Developer interface** — API-key based dev client
- **Flat + packaged code** — top-level modules plus `api/`, `core/`, `database/`, `models/`, `wallet/` packages

### Stack

Python 3 · Flask · PyMongo · python-dotenv

### Run

```bash
# 1. Install MongoDB and start mongod
# 2. Install dependencies
pip install -r requirements.txt

# 3. Start the node/API
python main.py
```

### API endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/wallet/new` | Create wallet |
| GET | `/wallet/balance/<address>` | Wallet balance |
| POST | `/transaction/new` | New transaction |
| POST | `/mine` | Mine pending transactions |
| GET | `/chain` | Full chain |

### Configuration

Edit `config.py` (`BLOCKCHAIN_CONFIG`):

- `MONGODB_URI` — defaults to `mongodb://localhost:27017`
- `MONGODB_DATABASE` — defaults to `corehiveai`
- Token params: `TOTAL_SUPPLY`, `INITIAL_DIFFICULTY`, `MINING_REWARD`, `BLOCK_TIME`
- `network_config.py` — node IP/port and API base URL

No secrets required — all values are local placeholders you can edit.

### Limitations

Early prototype — experimental/educational code, not audited, not for
production or real economic value. Superseded by the `corehiveai`
repository (SQLite + env-config version).

### ☕ Support this project

This project is open-source and free. If it helped you, consider supporting —
it keeps development and new bots coming.

[![Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/williandev)

**Crypto donations**

| Coin | Address |
|------|---------|
| Solana (SOL) | `G72iZdL88jHPgU3N2nPACVea9vrXJnMPBEwFp7MKg1S3` |
| Ethereum (ETH) | `0x9B61b863a3B88feCb98F7530e6Caf7D620a35E6f` |
| Bitcoin (BTC) | `bc1qc7ds7jtypuc9tu09x8txvx5pfxaap8qtae7at7` |

**Contact:** willianfcamara.dev@gmail.com

---

## 🇧🇷 Português

Primeira versão da blockchain CoreHiveAi — cadeia PoW com token próprio
(CHAI), API REST em Flask, persistência MongoDB, carteiras, mineração e
interface de desenvolvedor.

### Features

- **Token CHAI** — supply de 60M, dificuldade 4, recompensa de 50 CHAI
- **Blockchain PoW** — modelos de bloco/chain com mineração e validação
- **API REST Flask** — carteiras, transações, mineração e consulta da chain
- **MongoDB** — carteiras, transações, blocos, mineradores, devs, tarefas de computação
- **Interface de desenvolvedor** — cliente de API protegido por chave
- **Código flat + pacotes** — módulos na raiz + pacotes `api/`, `core/`, `database/`, `models/`, `wallet/`

### Stack

Python 3 · Flask · PyMongo · python-dotenv

### Como rodar

```bash
# 1. Instale o MongoDB e inicie o mongod
# 2. Instale as dependências
pip install -r requirements.txt

# 3. Inicie o nó/API
python main.py
```

### Configuração

Edite `config.py` (`BLOCKCHAIN_CONFIG`) — `MONGODB_URI`, parâmetros do
token; e `network_config.py` para IP/porta do nó. Não há segredos
necessários — todos os valores são placeholders locais.

### Limitações

Protótipo inicial — código experimental/educacional, sem auditoria, não
indicado para produção nem valor econômico real. Substituído pelo repo
`corehiveai` (versão SQLite + config por env).

### ☕ Apoie o projeto

Este projeto é open-source e gratuito. Se ele te ajudou, considere apoiar —
ajuda a manter o desenvolvimento e novos bots chegando.

[![Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/williandev)

**Doações em cripto**

| Moeda | Endereço |
|-------|----------|
| Solana (SOL) | `G72iZdL88jHPgU3N2nPACVea9vrXJnMPBEwFp7MKg1S3` |
| Ethereum (ETH) | `0x9B61b863a3B88feCb98F7530e6Caf7D620a35E6f` |
| Bitcoin (BTC) | `bc1qc7ds7jtypuc9tu09x8txvx5pfxaap8qtae7at7` |

**Contato:** willianfcamara.dev@gmail.com
