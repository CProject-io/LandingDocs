# Consensus Mechanism: Proof-of-Generation (PoG)

> **Status: design proposal.** This document describes intended behavior, not implemented software. See the [current status](https://github.com/CProject-io/LandingDocs#-current-status).

## What is Proof-of-Generation?

Proof-of-Generation (PoG) is the innovative consensus mechanism that powers the C-Project ecosystem. Unlike traditional models like Proof-of-Work (PoW) or Proof-of-Stake (PoS), the security and validation of the C-Project network are not based on massive energy consumption or capital accumulation.

Instead, PoG is founded on the **verifiable generation of energy from renewable sources**. It's a paradigm shift: from a consensus that *costs* energy to one that is *born* from it.

## How Does It Work?

PoG operates on C-Project's network of autonomous physical nodes. Each node is equipped with its own renewable energy generation (solar panels, wind turbines) and storage system. The process can be summarized in the following steps:

1.  **Generation and Measurement:** The node generates renewable energy. Integrated sensors and monitoring systems continuously measure the amount of energy produced and consumed.
2.  **Reporting to the Network:** Periodically, the node submits a report of its net energy generation to the blockchain. This report is its "proof of generation."
3.  **Multi-Layer Validation:** To make false reports harder, C-Project proposes a validation system. This may include corroborating data with external weather oracles, cross-validation between nearby nodes, and, in future phases, using data from integrated weather stations on the nodes themselves.
4.  **Validator Selection and Rewards:** Nodes that demonstrate consistent and verifiable energy generation become eligible to propose and validate blocks. Network rewards (in C-Project's native token) are distributed based on this energy contribution, directly incentivizing investment in clean energy infrastructure.

> **Open problem.** A node operator physically controls the sensor and what is connected to it. For example, they could feed it from the grid and stay within the range the weather model expects. Signed readings and weather comparison reduce implausible reports, but do not prove that the energy is renewable. Solving this, or limiting what can be gained by cheating, is a core research question for PoG.

## Why is PoG Important?

* **True Sustainability:** PoG is not just "carbon neutral"; it is "carbon negative" in spirit. It actively incentivizes the expansion of renewable energy generation capacity on a global scale.
* **Intrinsic Value:** By linking reward creation and network security to the real cost and physical effort of producing energy, the C-Project token gains a tangible and intrinsic backing, moving beyond pure speculation.
* **Security and Decentralization:** By eliminating the need for centralized mining farms or large capital for staking, PoG fosters a more geographically distributed and accessible network of validators, increasing resilience and censorship resistance.

PoG is more than a consensus algorithm; it's the engine of a circular, sustainable, and autonomous economy that powers the entire C-Project ecosystem.
