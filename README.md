# 🏛️ Autonomous Governance Vault & EVM Simulator

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-%5E0.8.19-363636?logo=solidity&logoColor=white)
![Security](https://img.shields.io/badge/Security-CEI_Pattern-success)
![Cryptography](https://img.shields.io/badge/Cryptography-SHA--256-purple)

A production-grade Decentralized Voting Protocol modeled through a custom Ethereum Virtual Machine (EVM) simulator. This architecture replaces traditional centralized databases with an immutable, cryptographically-linked state machine, enforcing strict governance without human intermediaries.

## 🚀 Architectural Engineering
* **Dual-Layer Implementation:** Features both the raw `VotingProtocol.sol` smart contract blueprint and a zero-dependency Python EVM simulator for rapid local validation.
* **Checks-Effects-Interactions (CEI):** Defends against reentrancy vulnerabilities by mutating `sender.voted = true` prior to executing external tally modifications.
* **Cryptographic Linked-List Ledger:** Replaces CRUD databases. Every transaction block is permanently sealed with a SHA-256 hash containing its parent's `prev_hash`.
* **Algorithmic Gas Profiling:** Integrates an $O(n)$ linear loop visualizer to monitor Ethereum Block Gas Limit bottlenecks dynamically during consensus tallying.
* **Regex Role-Based Access Control (RBAC):** Bypasses standard auth, requiring valid 42-character Ethereum Hex addresses, split between Chairperson (Admin) and Voter (Client) POVs.

## ⚙️ Deployment & Testing
Run the environment locally without any external dependencies or node modules.

**1. Launch the EVM Dashboard Node:**
```bash
python simulator/voting_evm_app.py
```
Access the Web3 Glassmorphism UI at http://localhost:8080/

**2. Run the Automated Security Failsafe Suite:**
```bash
python tests/test_evm_security.py
```

🔑 Demo Cryptographic Keys
* **Master Admin Node:** `0xDEC0DE1AB5000000000000000000000000002027`
* **Client Voter Node:** `0xAbC123fE56789dEf0123456789abcdef01234567`
