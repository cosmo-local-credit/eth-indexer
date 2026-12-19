# Data Guide for Researchers

This database (`chain_data`) contains indexed Ethereum blockchain events.


## 1. Schema Overview

Every event row links back to a `tx` row via `tx_id`. Contract addresses in event tables can be joined to `tokens` or `pools` for human-readable metadata.


### Table Reference

#### `tx` — Transaction records

| Column | Type | Description |
|---|---|---|
| `id` | INT | Internal surrogate key. |
| `tx_hash` | VARCHAR(66) | Full Ethereum transaction hash (`0x` + 64 hex chars). Unique. |
| `block_number` | INT | Block number this transaction was included in. |
| `date_block` | TIMESTAMP | Block timestamp in **UTC**. |
| `success` | BOOLEAN | `true` if the transaction was not reverted on-chain. |

---

#### `token_transfer` — ERC-20 Transfer events

| Column | Type | Description |
|---|---|---|
| `id` | INT | Surrogate key. |
| `tx_id` | INT | FK → `tx.id`. |
| `sender_address` | VARCHAR(42) | Address that sent tokens. |
| `recipient_address` | VARCHAR(42) | Address that received tokens. |
| `contract_address` | VARCHAR(42) | Token contract. Join to `tokens` for name/symbol. |
| `transfer_value` | NUMERIC | Raw on-chain integer amount (divide by `10^token_decimals`). |
| `log_index` | BIGINT | Position of this log entry within the transaction. Used together with `tx_id` to uniquely identify the event. |

---

#### `token_mint` — Token minting events

| Column | Type | Description |
|---|---|---|
| `id` | INT | Surrogate key. |
| `tx_id` | INT | FK → `tx.id`. |
| `minter_address` | VARCHAR(42) | Address that triggered the mint (usually a privileged operator). |
| `recipient_address` | VARCHAR(42) | Address that received the newly minted tokens. |
| `contract_address` | VARCHAR(42) | Token contract. |
| `mint_value` | NUMERIC | Raw on-chain integer amount. |
| `log_index` | BIGINT | Log position within the transaction. |

---

#### `token_burn` — Token burn / sink events

| Column | Type | Description |
|---|---|---|
| `id` | INT | Surrogate key. |
| `tx_id` | INT | FK → `tx.id`. |
| `burner_address` | VARCHAR(42) | Address that burned tokens. |
| `contract_address` | VARCHAR(42) | Token contract. |
| `burn_value` | NUMERIC | Raw on-chain integer amount. |
| `log_index` | BIGINT | Log position within the transaction. |

---

#### `faucet_give` — Faucet distribution events

| Column | Type | Description |
|---|---|---|
| `id` | INT | Surrogate key. |
| `tx_id` | INT | FK → `tx.id`. |
| `token_address` | VARCHAR(42) | Address of the token being distributed. |
| `recipient_address` | VARCHAR(42) | Address that received the faucet payout. |
| `contract_address` | VARCHAR(42) | Faucet contract that emitted the event. |
| `give_value` | NUMERIC | Raw on-chain integer amount. |
| `log_index` | BIGINT | Log position within the transaction. |

---

#### `pool_swap` — Liquidity pool swap events

| Column | Type | Description |
|---|---|---|
| `id` | INT | Surrogate key. |
| `tx_id` | INT | FK → `tx.id`. |
| `initiator_address` | VARCHAR(42) | Address that initiated the swap. |
| `token_in_address` | VARCHAR(42) | Token being sold into the pool. |
| `token_out_address` | VARCHAR(42) | Token being bought out of the pool. |
| `in_value` | NUMERIC | Raw amount of `token_in` sold. |
| `out_value` | NUMERIC | Raw amount of `token_out` received. |
| `fee` | NUMERIC | Pool fee in output-token base units for Protocol v1.1.0; separate from any additional protocol fee. Confirm event semantics for older contract versions before combining datasets. |
| `contract_address` | VARCHAR(42) | Pool contract. Join to `pools` for name/symbol. |
| `log_index` | BIGINT | Log position within the transaction. |

---

#### `pool_deposit` — Checked Pool deposit-path events

For rows whose linked `tx.success` is true, this table records the Pool's
`Deposit` event from an explicit `deposit()` call or the input leg of a swap.
Rows linked to a failed transaction describe attempted operations, not settled
movements; exclude them from successful flow totals. It is not a complete
ledger of everything received at a Pool address. An ordinary token send emits
a token-transfer event without a Pool `Deposit` event or reciprocal swap output.
The current CLC App **Deposit** action uses that ordinary-send path.

A successful swap can produce `token_transfer`, `pool_deposit`, and `pool_swap`
rows for the same input. Keep the raw evidence, but do not sum those amounts
as separate contributions. Reconcile incoming and outgoing token movements and
actual balances at a consistent block, within the tracker's recognized-contract
coverage. A Core activity label such as `deposited` is a derived classification,
not proof that `SwapPool.deposit()` was called.

Protocol v1.1.0's credit limit checks the current balance plus requested checked
input. Direct sends can put holdings above the threshold. At or above it, no
more of the same token can be swapped in until headroom returns; eligible
output swaps can still reduce holdings. See the maintained
[Pool reference](https://software.cosmolocal.credit/contracts/pools#credit-limits-and-direct-contributions)
and [indexer reference](https://software.cosmolocal.credit/eth-indexer/).

| Column | Type | Description |
|---|---|---|
| `id` | INT | Surrogate key. |
| `tx_id` | INT | FK → `tx.id`. |
| `initiator_address` | VARCHAR(42) | Address depositing into the pool. |
| `token_in_address` | VARCHAR(42) | Token being deposited. |
| `contract_address` | VARCHAR(42) | Pool contract. |
| `in_value` | NUMERIC | Raw on-chain integer amount deposited. |
| `log_index` | BIGINT | Log position within the transaction. |

---

#### `ownership_change` — Contract ownership transfer events

| Column | Type | Description |
|---|---|---|
| `id` | INT | Surrogate key. |
| `tx_id` | INT | FK → `tx.id`. |
| `previous_owner` | VARCHAR(42) | Address that previously owned the contract. |
| `new_owner` | VARCHAR(42) | Address that now owns the contract. |
| `contract_address` | VARCHAR(42) | Contract whose ownership changed. |
| `log_index` | BIGINT | Log position within the transaction. |

---

#### `tokens` — Token metadata

| Column | Type | Description |
|---|---|---|
| `id` | INT | Surrogate key. |
| `contract_address` | VARCHAR(42) | Unique token contract address. |
| `token_name` | TEXT | Human-readable name (e.g. `Grassroots Economics`). |
| `token_symbol` | TEXT | Ticker symbol (e.g. `GE`). |
| `token_decimals` | INT | Decimal places. Divide raw values by `10^token_decimals` for human units. |
| `sink_address` | VARCHAR(42) | Designated sink/burn address for this token, if any. |
| `removed` | BOOLEAN | `true` if the token has been de-listed from the indexer. |

---

#### `pools` — Pool metadata

| Column | Type | Description |
|---|---|---|
| `id` | INT | Surrogate key. |
| `contract_address` | VARCHAR(42) | Unique pool contract address. |
| `pool_name` | TEXT | Human-readable pool name. |
| `pool_symbol` | TEXT | Pool ticker symbol. |
| `removed` | BOOLEAN | `true` if the pool has been de-listed from the indexer. |

---

### Conventions

- **Addresses** are checksummed Ethereu maddresses i.e. hexadecimal with `0x` prefix, 42 characters total.
- **Values** are raw on-chain integers. To convert to a human-readable amount:
  ```sql
  transfer_value / power(10, t.token_decimals)
  ```
- **Timestamps** (`date_block`) are in UTC.
- **Idempotency**: each event is stored at most once, identified by `(tx_id, ..., log_index)`. Duplicate on-chain events within the same transaction are deduplicated using the log index.
- **Removed flag**: rows in `tokens` and `pools` with `removed = true` are contracts that the indexer has stopped tracking. They are kept for historical completeness.

---

## 2. Restoring the Dump

### Option A: Docker (recommended for local analysis)

```bash
docker run -d \
  --name chain-data \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DB=chain_data \
  -p 5432:5432 \
  postgres:18-alpine

pg_restore -h localhost -U postgres -d chain_data /path/to/dump.pgdump

psql -h localhost -U postgres -d chain_data -f /path/to/dump.sql
```

### Option B: Existing Postgres instance

```bash
# Create the database first
createdb -h localhost -U postgres chain_data

# Restore custom-format dump
pg_restore -h localhost -U postgres -d chain_data /path/to/dump.pgdump

# Or plain SQL
psql -h localhost -U postgres -d chain_data -f /path/to/dump.sql
```

---

## 3. Querying with DuckDB

[DuckDB](https://duckdb.org/) is a fast, in-process analytical SQL engine that runs locally with no server setup. It is well suited for ad-hoc analysis of this dataset.


