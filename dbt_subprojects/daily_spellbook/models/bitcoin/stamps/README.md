# Bitcoin Stamps

## About

Bitcoin Stamps is a protocol for embedding immutable data (primarily images and NFTs) into Bitcoin transaction outputs using bare multisig P2SH scripts. Unlike Bitcoin Ordinals which use witness data, Stamps store data directly in the UTXO set, ensuring permanent on-chain storage.

The `bitcoin.stamps*` models decode and analyze Bitcoin Stamps protocol transactions to provide insights into stamp creation, ownership, and trading activity.

## Bitcoin Stamps Protocol Overview

### Key Characteristics

- **Storage Method**: Data is encoded into bare multisig (P2MS) outputs, stored in the UTXO set
- **Immutability**: Data cannot be pruned as it's part of the UTXO set (unlike witness data)
- **Encoding**: Typically uses base64 or base85 encoding
- **Data Types**: Images (PNG, GIF, WebP), text, and other arbitrary data
- **Token Standards**:
  - STAMPS (original image stamps)
  - SRC-20 (fungible token standard, account-based)
  - SRC-721 (non-fungible token standard)

### Important: SRC-20 Token Model

SRC-20 tokens follow an **account-based model**, NOT a UTXO-based model:
- Balances are tracked per address in the indexer state
- Transfers are stamp inscriptions (op: "transfer") that update account balances
- Token ownership is NOT tied to specific UTXOs
- This differs from the stamp data itself, which IS stored in UTXOs

## Model Structure

The Bitcoin Stamps models follow a layered architecture:

### Layer 1: Base Data Extraction
- `bitcoin_stamps_outputs`: Identifies and decodes P2SH outputs containing stamp data
  - Filters transactions for bare multisig patterns
  - Extracts encoded data from output scripts
  - Links outputs to transactions and blocks

### Layer 2: Stamp Transactions (Future)
- `bitcoin_stamps_transactions`: Enriched transaction data for stamp creation and transfers
  - Transaction metadata (fees, size, confirmations)
  - Creator/sender addresses
  - Multiple stamp outputs per transaction

### Layer 3: Analytics (Future)
- `bitcoin_stamps_daily`: Daily aggregations of stamp activity
- `bitcoin_stamps_by_type`: Breakdown by encoding type and data format
- `bitcoin_src20_transfers`: SRC-20 token transfer events
- `bitcoin_src20_balances`: Current SRC-20 token balances per address

## Data Flow

```
Bitcoin Raw Transactions
         ↓
bitcoin_stamps_outputs (decode P2SH scripts)
         ↓
bitcoin_stamps_transactions (enrich with tx metadata)
         ↓
bitcoin_stamps_analytics (aggregate and analyze)
```

## Reference Documentation

- **Official Protocol**: [stampchain.io](https://stampchain.io)
- **SRC-20 Specification**: [GitHub - stampchain/btc_stamps](https://github.com/stampchain/btc_stamps)
- **Indexer Reference**: stampchain indexer implementation

## Maintenance

The Bitcoin Stamps models require:
- Monitoring for new stamp encoding formats
- Updates to decoding logic as protocol evolves
- Coordination with stampchain.io for protocol changes

## Usage Example

### Query: Recent Stamp Outputs

```sql
SELECT
  block_time,
  tx_hash,
  stamp_id,
  data_encoding,
  decoded_size,
  value / 1e8 AS btc_value
FROM bitcoin_stamps_outputs
WHERE block_time >= CURRENT_DATE - INTERVAL '7' DAY
ORDER BY block_time DESC
LIMIT 100
```

### Query: Daily Stamp Creation Volume

```sql
SELECT
  DATE_TRUNC('day', block_time) AS day,
  COUNT(*) AS stamp_count,
  SUM(decoded_size) AS total_bytes,
  AVG(value) AS avg_output_value
FROM bitcoin_stamps_outputs
GROUP BY 1
ORDER BY 1 DESC
```

## Contributing

When adding new models to the Bitcoin Stamps directory:
1. Follow the layered architecture (outputs → transactions → analytics)
2. Document all SRC-20 token logic carefully (account-based model)
3. Add appropriate tests for data quality
4. Update this README with new model descriptions
5. Coordinate with @stampchain for protocol accuracy
