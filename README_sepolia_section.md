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
