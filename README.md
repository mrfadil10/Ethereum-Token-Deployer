<div align="center">

# ⟠ Ethereum Token Deployer

**Standards-compliant ERC-20 and ERC-721 Solidity smart contracts built on OpenZeppelin for secure token creation and testnet deployment.**

[![Solidity](https://img.shields.io/badge/Solidity-0.8.x-363636?style=for-the-badge&logo=solidity&logoColor=white)](https://soliditylang.org/)
[![OpenZeppelin](https://img.shields.io/badge/OpenZeppelin-Contracts-4E5EE4?style=for-the-badge&logo=openzeppelin&logoColor=white)](https://www.openzeppelin.com/contracts)
[![Ethereum](https://img.shields.io/badge/Ethereum-ERC--20%20%7C%20ERC--721-3C3C3D?style=for-the-badge&logo=ethereum&logoColor=white)](https://ethereum.org/)
[![MetaMask](https://img.shields.io/badge/MetaMask-Wallet-F6851B?style=for-the-badge&logo=metamask&logoColor=white)](https://metamask.io/)

[Overview](#overview) • [Features](#key-features) • [Architecture](#architecture) • [Challenges](#engineering-challenges) • [Deployment Guide](#quick-start)

</div>

---

## Preview

> **Tip:** Add screenshots of your Remix IDE deployment, MetaMask confirmation, or block explorer verification under `docs/`.
>
> ```md
> ![Contract Deployment & Explorer Verification](docs/deployment.png)
> ```

| Contract Compilation | Testnet Verification |
| :---: | :---: |
| *Compiled via Remix IDE (`Solidity 0.8.x`)* | *Signed with MetaMask & verified on block explorer* |

---

## Overview

**Ethereum Token Deployer** is a smart contract engineering project focused on secure, standards-compliant token deployment on Ethereum networks. Built around battle-tested OpenZeppelin primitives, it eliminates common smart contract vulnerabilities while streamlining compilation, ABI inspection, verification, and wallet-signed deployment.

---

## Key Features

- **ERC-20 & ERC-721 Implementations** — Standardized fungible and non-fungible token contracts powered by OpenZeppelin.
- **Built-In Security Guardrails** — Ownership and role-based access control, supply constraints, and safe mint/transfer checks embedded directly in contract logic.
- **Checked Arithmetic** — Targets Solidity `0.8.x` with native overflow and underflow protection.
- **End-to-End Testnet Workflow** — Seamless compilation, unit verification, and transaction signing using Remix IDE and MetaMask.
- **Verification Ready** — Gas-conscious contract structure prepared for transparent on-chain source verification.

---

## Architecture

| Layer | Technology | Responsibility |
| :--- | :--- | :--- |
| **Smart Contracts** | Solidity `0.8.x` | Checked arithmetic, explicit visibility modifiers, and clean custom token extensions. |
| **Security Standards** | OpenZeppelin Contracts | Audited base implementations for ERC-20, ERC-721, and ownership/role-based permissions. |
| **Tooling & IDE** | Remix IDE | Interactive contract compilation, ABI inspection, and deterministic deployment scripting. |
| **Wallet & Network** | MetaMask & Testnets | Transaction signing, gas estimation, and live contract interaction on Ethereum test networks. |

```mermaid
flowchart LR
    Sol["Solidity 0.8.x Contracts"] --> OZ["OpenZeppelin Base\n(ERC-20 / ERC-721 / Ownable)"]
    OZ --> Remix["Remix IDE\nCompile & Verify in VM"]
    Remix --> MM["MetaMask\nGas Estimation & Signing"]
    MM --> Net["Ethereum Testnet\nOn-Chain Deployment"]
```

---

## Engineering Challenges

### 1. Preventing Common Smart Contract Vulnerabilities
- **Challenge:** Eliminating risks such as unauthorized minting, improper permissions, and integer edge cases.
- **Solution:** Built directly on OpenZeppelin's audited ERC standards and Solidity `0.8+` built-in overflow protection paired with strict ownership guards.

### 2. Validating Gas & State Transitions Before Deployment
- **Challenge:** Ensuring predictable contract behavior across varying gas conditions before publishing on-chain.
- **Solution:** Tested every state-changing function iteratively inside Remix VM and Ethereum testnets via MetaMask prior to finalizing deployment parameters.

---

## Quick Start

### Prerequisites

- [MetaMask](https://metamask.io/) browser extension configured with an Ethereum testnet (e.g., Sepolia) and test ETH
- Access to [Remix IDE](https://remix.ethereum.org/)

### Compile & Deploy

```bash
# 1. Clone the repository
git clone https://github.com/mrfadil10/Ethereum-Token-Deployer.git
cd Ethereum-Token-Deployer
```

1. Open [Remix IDE](https://remix.ethereum.org/) and load the `.sol` contract file(s) from the repository.
2. In the **Solidity Compiler** tab, select compiler version `0.8.x` and compile the contract.
3. In **Deploy & Run Transactions**, switch **Environment** to **Injected Provider - MetaMask**.
4. Provide any required constructor arguments (such as token name, symbol, or initial supply), click **Deploy**, and confirm the transaction in MetaMask.

> **Optional:** Update this section with your deployed testnet contract address and Etherscan/Blockscout verification link once published.

---

## Author

**Mohammed Fadil** — Smart Contract Developer

[![GitHub](https://img.shields.io/badge/GitHub-mrfadil10-181717?style=flat-square&logo=github)](https://github.com/mrfadil10)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mohammed_Fadil-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/mohammed-fadil-38616618b/)
[![Email](https://img.shields.io/badge/Email-mohamedfadel2077@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:mohamedfadel2077@gmail.com)
