# C-Project: System Architecture

> **Status: design proposal.** This document describes intended behavior, not implemented software. See the [current status](https://github.com/CProject-io/LandingDocs#-current-status).

## 1. Introduction
C-Project aims to build a network in which every member is a node. Nodes connect directly to each other and are designed to run on their own renewable energy, so that the network is harder to censor or shut down. A blockchain operates over that network to support communication and the exchange of value.

## 2. Software Architecture
### 2.1. Blockchain Framework
The C-Project blockchain will be built as a fork of Substrate, a modular and extensible framework developed by Parity Technologies. Substrate allows for high flexibility in customizing the consensus layer, governance mechanisms, and runtime modules, aligning well with C-Project's need for custom modules.
#### 2.1.1. Consensus

Block security will rely on an **established consensus mechanism**, which has not been selected yet. Generated energy gives no right to validate blocks. A pilot could start with a small set of known validators, which Substrate supports, and open up later.

#### 2.1.2. Operating over the Mesh

The blockchain has to work over the project's own network, where links can be slow and nodes can be disconnected for a while. Long-range radio such as LoRa can carry short messages, but we do not expect it to synchronize a full blockchain. Which links the chain needs, and what happens when part of the network is isolated, are open questions.

Paid services, such as storage or computation, are a possible addition. Each would need its own proof, and none has been designed.

#### 2.1.3. Generation Records (PoG)

[Proof of Generation](PoG.md) records the energy a node reports and how plausible it is. The proposed checks are:

1.  **Direct measurement:** a sensor module coupled to the generator measures the energy produced (`E_measured`), signs the reading and sends it to the node's auditor, which verifies the signature and the timestamp.
2.  **Electrical behavior and light reference:** the meter checks whether the source behaves like a solar panel, and whether its changes match an independent light reference nearby.
3.  **Contextual estimation:** the auditor estimates the expected energy (`E_estimated`) from the generator's specifications, its location and weather data.
4.  **Reconciliation:** if the difference between both values is within a tolerance threshold (`PoG_Tolerance`), the report is recorded as **Plausible**. Otherwise it is recorded as **Needs review**.
5.  **Transparency:** the inputs and the result are recorded so that others can audit them.

A plausible record gives no votes and, for now, no reward.

> **Known limit.** A node operator physically controls the sensor and what is connected to it. These checks reduce implausible reports, but do not prove that the energy is renewable. See [why the design changed](PoG.md#why-the-design-changed).

- **Key Runtime Modules (Pallets)**
  - `pallet-energy-oracle`: Records energy reports and the result of the PoG checks.
  - `pallet-tokenomics`: Would support the exchange of value between members. Its rules have not been defined.
  - `pallet-services` (possible): Would record paid services and the result of their proofs.
  - `pallet-governance`: Would support shared decisions, if they are recorded on the blockchain. Its model has not been defined.

### 2.2. Data Flow and Interactions
- **On-Chain Logic**
  - Smart contracts handle validation, transaction processing, and token management.
  - Runtime modules enforce consensus rules and manage state transitions.

- **Off-Chain Workers**
  - Fetch and validate real-world energy data from physical nodes.
  - Perform complex computations to minimize on-chain resource usage.

- **API and Middleware**
  - GraphQL and RESTful APIs for external applications to interact with the network.
  - Middleware services to facilitate integration with energy monitoring systems.

## 3. Hardware Architecture
### 3.1. Physical Node Design
C-Project nodes will be physically autonomous units that generate renewable energy and participate in the network. Each node is equipped with the following components:

- **Computing Unit**
  - Raspberry Pi or NVIDIA Jetson devices with ARM architecture.
  - 4-8 GB RAM, 32-64 GB SSD for local blockchain data storage.
  - Low power consumption (<15W) to maintain energy efficiency.

- **Energy Generation**
  - Solar panels (100W to 300W capacity) with MPPT charge controllers.
  - Wind turbines (50W to 200W) for complementary energy generation.

- **Energy Storage and Management**
  - Lithium-ion battery packs (500Wh to 2000Wh capacity).
  - Battery management systems (BMS) to optimize charge cycles and longevity.
  - Inverters and voltage regulators to ensure stable power supply to the computing unit.

- **Connectivity and Communication**
  - Wi-Fi and Ethernet for network connectivity.
  - LoRaWAN modules for low-power, long-range communication in rural areas.

### 3.2. Autonomy and Sustainability
- **Energy Autonomy**
  - Nodes are designed to operate independently, harnessing and storing renewable energy locally.
  - Energy-efficient hardware selection ensures prolonged operation even in low-energy conditions.

- **Failover Mechanisms**
  - Nodes automatically switch to battery power during periods of low renewable energy generation.
  - Software-based energy management to prioritize essential operations during low battery states.

## 4. Security and Governance
### 4.1. Network Security
- End-to-end encryption for data transmitted between nodes.
- Automated vulnerability scanning and dependency checks during software updates.
- Hardware security modules (HSM) for private key storage in physical nodes.

### 4.2. Governance Model
- How decisions would be shared, for example through a DAO, is still open. How votes are assigned is open too; generated energy gives no votes (see [Governance](governance.md)).
- Governance is integrated into the blockchain using the `pallet-governance` module, enabling transparent and democratic decision-making.

## 5. Conclusion
C-Project's architecture combines advanced blockchain technology with physical infrastructure to create a network that its members build, power and run themselves. The aim is communication and exchange of value that are harder to censor or shut down.


