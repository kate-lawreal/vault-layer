# 🏦 VaultLayer Protocol

**Unlock Bitcoin’s dormant potential through verifiable collateral vaults.**
Borrow against your BTC holdings without surrendering ownership or missing potential gains — secured by Bitcoin’s final settlement and powered by the Stacks blockchain.

---

## 📘 Overview

**VaultLayer** is a decentralized liquidity protocol that enables Bitcoin holders to access synthetic liquidity while retaining full BTC exposure. Users deposit collateral (e.g., BTC, STX) into overcollateralized vaults to generate loans in stable assets, all managed through transparent smart contract logic on the Stacks blockchain.

The protocol is designed to maintain **Bitcoin-aligned settlement finality**, **automated liquidation safeguards**, and **on-chain collateral verification**, ensuring users can safely unlock liquidity without central intermediaries.

---

## ⚙️ System Overview

At its core, **VaultLayer** combines three major layers of functionality:

1. **Collateral Vault Management**
   Users deposit Bitcoin or STX as collateral. These deposits are tracked in an overcollateralized vault structure tied to a dynamic oracle-driven price feed.

2. **Loan Issuance and Repayment Engine**
   Borrowers can generate synthetic loans based on the value of their collateral. The system tracks interest accrual, collateral ratios, and enforces repayment or liquidation conditions.

3. **Oracle and Liquidation Layer**
   The protocol integrates price feeds for supported assets to maintain accurate collateral ratios. When collateral ratios fall below thresholds, automated liquidation procedures are triggered to protect protocol solvency.

---

## 🧩 Contract Architecture

| Component                            | Type                   | Description                                                                                  |
| ------------------------------------ | ---------------------- | -------------------------------------------------------------------------------------------- |
| **Protocol Constants**               | Configuration          | Defines authorized assets, base parameters, and error codes.                                 |
| **Platform Configuration Variables** | Global State           | Stores operational parameters like collateral ratios, liquidation thresholds, and fee rates. |
| **Core Data Maps**                   | Storage Layer          | Manages user loans, system metrics, and asset price feeds.                                   |
| **Helper Functions**                 | Internal Logic         | Calculates ratios, validates input, and automates liquidation/interest logic.                |
| **Administrative Functions**         | Governance             | Allows contract owner to initialize and update protocol configurations.                      |
| **Core Protocol Operations**         | User Interaction Layer | Handles deposits, loan creation, repayment, and liquidation events.                          |

### Contract Data Model

* **loans**
  Stores all loan instances keyed by a unique `loan-id`.

  ```clarity
  { borrower, collateral-amount, loan-amount, interest-rate, start-height, last-interest-calc, status }
  ```

* **user-loans**
  Tracks all active loan IDs for a given user.

  ```clarity
  { active-loans: (list 10 uint) }
  ```

* **collateral-prices**
  Oracle mapping of supported asset symbols to latest verified prices.

  ```clarity
  { asset: (string-ascii 3), price: uint }
  ```

---

## 🔄 Data Flow (Conceptual)

```mermaid
flowchart TD
    A[User Deposits Collateral] --> B[Collateral Stored in Vault]
    B --> C[Price Feed Updates BTC/STX Values]
    C --> D[Loan Request Validation]
    D --> E[Loan Issued with Loan ID]
    E --> F[Interest Accrual over Blocks]
    F --> G[User Repays Loan or Triggers Liquidation]
    G --> H[Collateral Released or Seized]
    H --> I[System Metrics Updated]
```

---

## 🛠️ Key Functions

### Administrative

| Function                                       | Description                                                    |
| ---------------------------------------------- | -------------------------------------------------------------- |
| `(initialize-platform)`                        | Activates protocol after deployment.                           |
| `(update-collateral-ratio new-ratio)`          | Adjusts minimum collateralization ratio (default: 150%).       |
| `(update-liquidation-threshold new-threshold)` | Sets collateral liquidation trigger threshold (default: 120%). |
| `(update-price-feed asset new-price)`          | Updates oracle prices for BTC/STX assets.                      |

### Core Operations

| Function                                | Description                                                   |
| --------------------------------------- | ------------------------------------------------------------- |
| `(deposit-collateral amount)`           | Increases protocol collateral pool and user vault balance.    |
| `(request-loan collateral loan-amount)` | Opens a loan position if sufficient collateral ratio is met.  |
| `(repay-loan loan-id amount)`           | Repays outstanding principal + interest, releases collateral. |

### Read-Only Functions

| Function                     | Description                                                   |
| ---------------------------- | ------------------------------------------------------------- |
| `(get-loan-details loan-id)` | Returns loan metadata and current state.                      |
| `(get-user-loans user)`      | Lists all active loans for a user.                            |
| `(get-platform-stats)`       | Displays total BTC locked, total loans, and ratio parameters. |
| `(get-valid-assets)`         | Returns supported assets (BTC, STX).                          |

---

## 🧮 Risk and Liquidation Logic

* **Minimum Collateral Ratio:**
  Defined by `(var-get minimum-collateral-ratio)` – ensures vaults remain overcollateralized.

* **Liquidation Threshold:**
  When the live collateral ratio ≤ liquidation threshold, `check-liquidation` triggers `liquidate-position`, marking the loan as “liquidated” and removing it from the user index.

* **Interest Accrual:**
  Computed based on block height difference since last interest calculation using:

  ```clarity
  (/ (* principal rate) (* u100 u144))
  ```

---

## 🪙 Asset and Oracle Management

* **Valid Assets:**
  The protocol currently supports `"BTC"` and `"STX"` as collateral.
  Additional assets may be integrated in future iterations via governance proposals.

* **Price Validation:**
  Oracle prices are updated by the contract owner or designated governance contract using `(update-price-feed)`, ensuring integrity of collateral valuation.

---

## 🔐 Security & Authorization

* All administrative operations are gated by:

  ```clarity
  (asserts! (is-eq tx-sender CONTRACT-OWNER) ERR-NOT-AUTHORIZED)
  ```

* Loan and repayment actions enforce borrower ownership and active status validation.
* All arithmetic and state updates are explicitly checked for validity and upper limits.

---

## 📊 Protocol Metrics

| Metric               | Variable                                      | Description |
| -------------------- | --------------------------------------------- | ----------- |
| `total-btc-locked`   | Tracks total BTC collateral across all loans. |             |
| `total-loans-issued` | Monitors total loans ever created.            |             |
| `platform-fee-rate`  | Placeholder for future fee model integration. |             |

---

## 🧠 Design Principles

* **Bitcoin Settlement Finality:**
  All positions and value states ultimately anchor to BTC-backed trust assumptions.
* **Overcollateralization:**
  Protects the protocol and liquidity providers from undercollateralized risk.
* **Transparent On-Chain Logic:**
  Every loan, liquidation, and repayment is verifiable and immutable.
* **Modular Upgradability:**
  Admin functions allow controlled parameter tuning without redeployment.
