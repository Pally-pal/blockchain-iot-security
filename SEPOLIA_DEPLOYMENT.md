# Sepolia Testnet Deployment

This project was developed and tested locally on Ganache, then deployed to the **Ethereum Sepolia public testnet**. The live API at <https://blockchain-iot-security-1.onrender.com> registers IoT data hashes on this deployment, and every record is publicly verifiable on Etherscan.

## Deployment details

| Item | Value |
|---|---|
| Network | Ethereum Sepolia testnet (chain ID `11155111`) |
| Smart contract | `IoTDataRegistry` (Solidity) |
| Contract address | [`0x445c32637ae8B50907D62B5a99480140f78f53B7`](https://sepolia.etherscan.io/address/0x445c32637ae8B50907D62B5a99480140f78f53B7) |
| Deployer (contract creator) | [`0x5f9F85547e95C3c24959Ceb4855A5E8C162007D5`](https://sepolia.etherscan.io/address/0x5f9F85547e95C3c24959Ceb4855A5E8C162007D5) |
| Deployed | Mid-May 2026 (see the contract-creation transaction on Etherscan for the exact date) |
| Transactions on the contract | 12 in total (as of 6 December 2026) |
| RPC provider | Alchemy Sepolia endpoint (API key kept in environment variables, not in this repo) |
| Backend | Flask REST API hosted on Render |

## Registered data transactions

These are `registerData` transactions sent by the deployed API. Each one stores the SHA-256 hash of an IoT sensor record on-chain.

| # | Transaction hash |
|---|---|
| 1 | [`0x0b4bffd37be3413da6daf4621961c5b58440d38edf9258f1891b1c76c82097e4`](https://sepolia.etherscan.io/tx/0x0b4bffd37be3413da6daf4621961c5b58440d38edf9258f1891b1c76c82097e4) |
| 2 | [`0x2159a64cd28d4010c9df1ef5716c2c16d082f981926cf191fb6918d475ff1f1b`](https://sepolia.etherscan.io/tx/0x2159a64cd28d4010c9df1ef5716c2c16d082f981926cf191fb6918d475ff1f1b) |
| 3 | [`0xb1c2e39437f01b61476273d88c0bf1e46974d963b2793557b96b7ca66f573781`](https://sepolia.etherscan.io/tx/0xb1c2e39437f01b61476273d88c0bf1e46974d963b2793557b96b7ca66f573781) |

The full list is on the contract's [Transactions tab](https://sepolia.etherscan.io/address/0x445c32637ae8B50907D62B5a99480140f78f53B7).

## How to verify

1. Open the contract link above and select the **Transactions** tab.
2. The method ID `0x49b29bd6` is the selector of `registerData(bytes32,string)`. Etherscan shows the raw selector because the contract source is not yet verified there.
3. Open any transaction and expand **Input Data**. The first 32-byte value after the selector is the SHA-256 data hash that the app returned as `data_hash` when the record was registered.
4. The block number and timestamp on each transaction page show when the record was committed. Gas used per registration is about 165,000 (see the `gas_used` field returned by `/api/register`).

## Evidence screenshots

**Contract page on Sepolia Etherscan** (creator is the deployer wallet above):

![Contract overview on Sepolia Etherscan](docs/sepolia-evidence/contract-overview.jpg)

**Contract transactions** (12 total, method `0x49b29bd6`):

![Contract transactions on Sepolia Etherscan](docs/sepolia-evidence/contract-transactions.jpg)

## Security note

The RPC API key and the deployer private key are supplied through environment variables (see `.env.template`) and are never committed to this repository.
