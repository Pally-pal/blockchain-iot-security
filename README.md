# IoT Blockchain Security System

An IoT data-integrity and audit prototype: it hashes sensor payloads, records the hash and basic metadata in a blockchain registry, and provides a REST API and dashboard for registration, verification, and audit. The system runs on Ethereum Sepolia for public testnet deployments. The current implementation is a prototype, not a production security or consent system. It is being explored as a foundation for a future community-controlled consent layer; that future direction is not implemented today.

**Author:** Oyelade Paul Oluwafemi  
**Institution:** Osun State University, Osogbo

> **Privacy warning:** Do not upload personal or health data to this repository or to a public testnet. Public-testnet transactions and their metadata are permanent and publicly visible.

## What the prototype does

- Computes SHA-256 hashes of IoT sensor payloads.
- Registers a hash with a device ID on the `IoTDataRegistry` smart contract.
- Supports Ethereum Sepolia testnet registration and verification through the live API.
- Checks whether a payload's hash has a matching registered record.
- Exposes API endpoints and a web dashboard for registration, verification, health, statistics, and audit views.
- Includes an anomaly-detection component; its predictions are experimental and are not a guarantee of safety or accuracy.

### What is stored on-chain and off-chain

The registration flow sends the **data hash** and **device ID** to the contract. The contract also records the registering wallet address and block timestamp. The raw sensor payload is not written to the contract. During a request, the API receives the raw payload to calculate its hash; dataset files and generated local processing/results files may also contain raw readings. Keep those files on systems you control, and do not commit sensitive data. This prototype does not implement IPFS or another durable off-chain data store.

## Live Deployment on Sepolia Testnet

The system runs against a real public blockchain, not just a local Ganache network. The `IoTDataRegistry` smart contract is deployed on **Ethereum Sepolia** and is used by the live API at <https://blockchain-iot-security-1.onrender.com>.

| Item | Value |
|---|---|
| Network | Ethereum Sepolia testnet (chain ID `11155111`) |
| Contract address | [`0x445c32637ae8B50907D62B5a99480140f78f53B7`](https://sepolia.etherscan.io/address/0x445c32637ae8B50907D62B5a99480140f78f53B7) |
| Deployer | [`0x5f9F85547e95C3c24959Ceb4855A5E8C162007D5`](https://sepolia.etherscan.io/address/0x5f9F85547e95C3c24959Ceb4855A5E8C162007D5) |
| Example transaction | [`0x0b4bffd3…c82097e4`](https://sepolia.etherscan.io/tx/0x0b4bffd37be3413da6daf4621961c5b58440d38edf9258f1891b1c76c82097e4) |

Each registered sensor record is hashed with SHA-256 and stored on-chain through `registerData`. Anyone can confirm this on Etherscan.

![Contract transactions on Sepolia Etherscan](docs/sepolia-evidence/contract-transactions.jpg)

Full details, more transaction links and verification steps are in [SEPOLIA_DEPLOYMENT.md](SEPOLIA_DEPLOYMENT.md). Ganache is still supported for local development and testing.

## Dataset

Testing and anomaly-detection development refer to Kaggle's [Environmental Sensor Telemetry Data (132k)](https://www.kaggle.com/datasets/garystafford/environmental-sensor-data-132k), a public environmental/IoT sensor readings dataset (AWS sensor readings). It contains sensor telemetry rather than personal or health records; device identifiers may appear in the data. The repository currently includes a `sensor_data.csv` file, so check that file against the dataset's current Kaggle licence and terms before redistributing it. If redistribution is not permitted, remove the copy from the repository and keep only the Kaggle link and instructions for obtaining it. Do not upload personal or health data to this repo or to a public testnet.

## Run locally

### Requirements

- Python 3.9+
- Node.js and npm
- Ganache CLI for local development, or a separately configured supported RPC endpoint

### Install

```bash
git clone https://github.com/Pally-pal/blockchain-iot-security.git
cd blockchain-iot-security
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate
pip install -r requirements.txt
npm install
```

Create a local `.env` file only if your setup needs environment configuration. Never commit it, private keys, RPC provider URLs containing API keys, or other credentials. The repository's `.gitignore` already excludes `.env` files. `.env.template` is a template and should contain no secret values.

### Local Ganache development

Start Ganache in one terminal:

```bash
ganache-cli --port 8545 --networkId 1337 --accounts 10
```

Deploy to the configured local network using the project's deployment instructions and ensure the generated contract info is available to the backend. Then start the API:

```bash
python src/api_server_complete.py
```

The API defaults to `http://localhost:5000`. The frontend can be served separately from `frontend/` (for example with `python -m http.server 8000`) and opened at `http://localhost:8000`.

For Sepolia deployment, configure the Hardhat Sepolia RPC URL and signer through environment variables without placing their values in source control. The current Python client supports RPC and account configuration through environment variables; configure and verify the backend's RPC, account, and contract settings before using it against a testnet. Test only with non-sensitive sample data and testnet funds.

## API overview

- `GET /api/health` — service and blockchain status
- `POST /api/register` — accept `device_id` and `sensor_data`, hash the payload, and submit its hash and device ID to the contract
- `POST /api/verify` — check a payload against registered records
- `POST /api/hash` — compute a hash without registering it
- `GET /api/records` — total registered records
- `GET /api/stats` — system statistics
- `GET /api/audit` — audit report

Example registration request:

```json
{
  "device_id": "DEVICE_001",
  "sensor_data": {
    "temperature": 25.5,
    "humidity": 60.2
  }
}
```

## Known limitations

- Supports local Ganache development and public Ethereum Sepolia testnet configuration.
- Uses a single configured account for blockchain transactions.
- The API has no user authentication or role-based access control. The smart contract's `registerData` function is public; this is not an RBAC implementation.
- Raw payloads are processed by the API and may exist in local dataset or generated result files; there is no managed off-chain storage service.
- The prototype uses a public sensor dataset and is not connected to a production real-time IoT stream.
- No measured test success rate is claimed here.
- The live demo is listed at [blockchain-iot-security-1.onrender.com](https://blockchain-iot-security-1.onrender.com); availability can depend on the hosting service and its current configuration.

## Roadmap (planned, not yet implemented)

Extending this audit prototype into a community-controlled consent layer for mental health data: give, change and withdraw consent; visible access logs; community-governed access requests. Personal records stay off-chain, and only hashes and consent records go on-chain. Tested so far on Sepolia with a public IoT sensor dataset only.

The consent-layer capabilities in this roadmap are planned work, not features of the current application. The Sepolia/testing statement should be read alongside the deployment evidence above: the repository documents the live contract and known registerData transactions.

## Further work

- Add authentication and authorization only after a threat model and security review.
- Add real-time IoT ingestion and additional verified networks.
- Evaluate the anomaly detector with documented data splits and results.
- Consider a privacy-conscious off-chain storage design; IPFS is not implemented.
- Improve performance, monitoring, and deployment documentation.

## Development and tests

```bash
pytest tests/ -v
python src/api_test_script.py
```

See the [Ethereum documentation](https://ethereum.org/en/developers/), [Solidity documentation](https://soliditylang.org/), [Web3.py documentation](https://web3py.readthedocs.io/), [Flask documentation](https://flask.palletsprojects.com/), and [Hardhat documentation](https://hardhat.org/).

## License

This project is released under the MIT License. See [LICENSE](LICENSE).
