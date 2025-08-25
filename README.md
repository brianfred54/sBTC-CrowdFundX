
# sBTC-CrowdfundX: A Clarity-based Decentralized Crowdfunding Platform

## Overview

CrowdfundX is a Clarity smart contract designed for the Stacks blockchain, enabling decentralized crowdfunding with transparent investment, voting, and project validation mechanisms. This contract allows users to propose new projects, invest in them, and collectively vote to validate initiatives, all while ensuring robust rules and constraints to maintain system integrity.

---

## 📌 Features

* **Project Creation** with strict validation of title, description, and funding goal.
* **Decentralized Investment** with safeguards for minimum and maximum contributions.
* **Voting Mechanism** to validate community consensus on projects.
* **Duplicate Title Prevention** to avoid spam and confusion.
* **Auto-expiring Projects** with block height–based deadlines.
* **Investor Records** with timestamps and auditability.
* **Efficient Use of Maps** to track project, investment, and vote data.
* **Error Handling** with predefined error codes for clarity and debugging.

---

## 📦 Contract Constants

| Constant Name            | Value         | Description                   |
| ------------------------ | ------------- | ----------------------------- |
| `contract-owner`         | `tx-sender`   | The initiator of the contract |
| `min-investment`         | `u1000000`    | Minimum investment: 1 STX     |
| `max-investment`         | `u1000000000` | Maximum investment: 1000 STX  |
| `voting-period`          | `u144`        | Voting duration (\~1 day)     |
| `min-vote-threshold`     | `u500000`     | Minimum votes required        |
| `min-title-length`       | `u4`          | Minimum title length          |
| `max-title-length`       | `u50`         | Maximum title length          |
| `min-description-length` | `u10`         | Minimum description length    |
| `max-description-length` | `u500`        | Maximum description length    |

---

## ❗ Error Codes

| Error                         | Code   | Description                          |
| ----------------------------- | ------ | ------------------------------------ |
| `ERR-NOT-AUTHORIZED`          | `u401` | Unauthorized action                  |
| `ERR-INVALID-AMOUNT`          | `u402` | Invalid funding or investment amount |
| `ERR-PROJECT-NOT-FOUND`       | `u404` | Project doesn't exist                |
| `ERR-PROJECT-EXPIRED`         | `u405` | Investment window closed             |
| `ERR-ALREADY-VOTED`           | `u406` | Duplicate vote                       |
| `ERR-INVALID-TITLE`           | `u407` | Invalid title format                 |
| `ERR-INVALID-DESCRIPTION`     | `u408` | Invalid description                  |
| `ERR-INVALID-PROJECT-ID`      | `u409` | Invalid or nonexistent project       |
| `ERR-MAX-INVESTMENT-EXCEEDED` | `u410` | Exceeds allowed investment           |
| `ERR-ZERO-AMOUNT`             | `u411` | Cannot invest zero                   |
| `ERR-PROJECT-INACTIVE`        | `u412` | Cannot invest in inactive project    |
| `ERR-DUPLICATE-TITLE`         | `u413` | Title already used                   |

---

## 🛠 Data Structures

### Variables

* `project-counter`: Tracks number of created projects.

### Maps

* `projects`: Stores metadata and state for each project.
* `project-titles`: Prevents duplicate project titles.
* `investments`: Tracks investment per user per project.
* `votes`: Tracks votes per user per project.
* `vote-counts`: Aggregates positive/negative votes.

---

## ✅ Key Functions

### Public

#### `create-project(title, description, funding-goal)`

* Validates and registers a new crowdfunding project.
* Initializes vote tracking and status.

#### `invest(project-id, amount)`

* Validates and records an investment in an active project.
* Transfers STX from the investor to the contract.

### Private

#### `is-valid-title(title)`

* Ensures title length is valid and unique.

#### `is-valid-description(description)`

* Ensures description meets formatting and length requirements.

#### `is-valid-project-id(project-id)`

* Confirms the existence of a project.

#### `is-valid-amount(amount)`

* Checks if amount is within accepted range.

#### `is-project-active(project-id)`

* Validates project status and expiry.

#### `set-vote-counts(project-id)`

* Initializes vote count record for a project.

---

## 🧪 Example Workflow

1. **Alice** creates a project with a goal of 100 STX.
2. **Bob** invests 10 STX into Alice's project.
3. Other users vote to support or reject the project.
4. After the voting period, funding continues if the project is valid and still active.

---
