# LandingDocs

# C-Project: Official Repository

Welcome to the official repository of C-Project. This repository is the cornerstone of C-Project's documentation and governance, housing all the necessary information, guidelines, and resources for contributors, developers, and community members.

## 🧬 What is C-Project?
C-Project is an open-source initiative to build a network in which **every member is a node**. Nodes connect directly to each other, in an ad hoc style, instead of depending on an internet provider. The idea has three connected parts:

1. **A network made by its members:** open hardware that anyone can build. Each node relays messages for the others, and the network finds another path when one goes down.
2. **Self-sustaining nodes:** each node is designed to run on its own renewable energy. A network that needs neither a central provider nor the power grid is harder to censor or shut down.
3. **A blockchain that operates over the network:** it is intended to support the protocols for communication and for exchanging value between members.

Each node would run a dedicated operating system, the C-Project OS, that brings these parts together.

* **Checking that nodes are self-sustaining (under research):** we are exploring ways to check that a node runs on its own renewable energy, under the name [Proof of Generation (PoG)](https://github.com/CProject-io/LandingDocs/blob/main/%F0%9F%93%81%20docs/PoG.md). So far, our simulations and cost estimates show that energy reports can be faked cheaply. For that reason PoG gives no votes and is not the consensus mechanism.

### What we have not solved

- **Censorship resistance is a goal, not a proven property.** Radio links can be jammed or located, and long distances may still need internet gateways.
- **We cannot yet prove that a node's energy is renewable.**
- **We have not defined how the network would cover its costs.** Paid services, such as storage or remote monitoring, are one possibility, not the purpose of the project.

## 📊 Current Status

C-Project is in the **design and research stage**. **Nothing has been built yet: there is no node hardware or node software.** What exists is documentation, simulated experiments and a [network test with four virtual nodes](https://github.com/CProject-io/nodo/blob/main/experiments/red-minima/README.en.md) on one computer. The current priorities are repeating that test with real radios and testing the generation checks on real hardware.

| Component | Status |
|---|---|
| Network | Tested with four virtual nodes; no radios yet; protocols not yet selected |
| Blockchain and consensus | Design and research; consensus not yet selected |
| Node hardware | Guidelines and energy estimates; nothing built |
| Generation validators (PoG) | Simulated, with test software; no hardware built |
| Node OS | Concept; no code |
| Internal economy, token and governance | Open question; no token has been issued |
| Integration of components | Not started |

## 🌍 Our Philosophy
C-Project is driven by the belief that people should be able to communicate and exchange value over a network they build and power themselves. We believe in the power of open-source collaboration to solve global challenges. Our approach emphasizes transparency, inclusivity, and a meritocratic governance model where every contribution counts.

## 🎯 Objective of the LandingDocs Repository
The LandingDocs repository serves multiple key purposes:
- 📑 **Documentation Hub**: Centralized access to all project documents, including technical guides, governance policies, and API references.
- 👨‍💻 **Contribution Guidelines**: Clear instructions on how to contribute to the project, ensuring consistent and high-quality code and documentation.
- 🛡️ **Security & Best Practices**: Guidelines for maintaining a secure, resilient, and efficient codebase.
- 🚀 **Roadmap & Vision**: Transparency into the future development plans and strategic goals of C-Project.

## 📂 Repository Structure & 📄 Landing Docs

- [README (here)](https://github.com/CProject-io/LandingDocs/blob/main/README.md)
- [Contributing Guidelines](https://github.com/CProject-io/LandingDocs/blob/main/CONTRIBUTING.md)
- [Code of Conduct](https://github.com/CProject-io/LandingDocs/blob/main/CODE_OF_CONDUCT.md)
- [Security Policy](https://github.com/CProject-io/LandingDocs/blob/main/SECURITY.md)
- [Troubleshooting](https://github.com/CProject-io/LandingDocs/blob/main/TROUBLESHOOTING.md)

## 📁 Docs (`/docs`)

- [System Architecture](https://github.com/CProject-io/LandingDocs/blob/main/%F0%9F%93%81%20docs/architecture.md)
- [Node OS & Parallel Network](https://github.com/CProject-io/LandingDocs/blob/main/%F0%9F%93%81%20docs/os-and-parallel-network.md)
- [How It Works (diagrams)](https://github.com/CProject-io/LandingDocs/blob/main/%F0%9F%93%81%20docs/how-it-works.md)
- [Proof of Generation](https://github.com/CProject-io/LandingDocs/blob/main/%F0%9F%93%81%20docs/PoG.md)
- [Installation Guide](https://github.com/CProject-io/LandingDocs/blob/main/%F0%9F%93%81%20docs/installation.md)
- [Usage Guide](https://github.com/CProject-io/LandingDocs/blob/main/%F0%9F%93%81%20docs/usage.md)
- [Governance](https://github.com/CProject-io/LandingDocs/blob/main/%F0%9F%93%81%20docs/governance.md)
- [Roadmap](https://github.com/CProject-io/LandingDocs/blob/main/%F0%9F%93%81%20docs/roadmap.md)

### 📄 API Docs (`/docs/api`)

- [Overview](https://github.com/CProject-io/LandingDocs/blob/main/%F0%9F%93%81%20docs/api/overview.md)
- [Endpoints](https://github.com/CProject-io/LandingDocs/blob/main/%F0%9F%93%81%20docs/api/endpoints.md)
- [Authentication](https://github.com/CProject-io/LandingDocs/blob/main/%F0%9F%93%81%20docs/api/authentication.md)

## 📁 Wikis (`/wikis`)

- [Project History](https://github.com/CProject-io/LandingDocs/blob/main/%F0%9F%93%81%20wikis/history.md)
- [Philosophy](https://github.com/CProject-io/LandingDocs/blob/main/%F0%9F%93%81%20wikis/philosophy.md)
- [Best Practices](https://github.com/CProject-io/LandingDocs/blob/main/%F0%9F%93%81%20wikis/best-practices.md)

## 📁 Policies (`/policies`)

- [Repository Management](https://github.com/CProject-io/LandingDocs/blob/main/%F0%9F%93%81%20policies/repository-management.md)
- [Code Review Process](https://github.com/CProject-io/LandingDocs/blob/main/%F0%9F%93%81%20policies/code-review.md)
- [Security Policy](https://github.com/CProject-io/LandingDocs/blob/main/%F0%9F%93%81%20policies/security-policy.md)

## 📁 Assets (`/assets`)

- [Logos](https://github.com/CProject-io/LandingDocs/blob/main/%F0%9F%93%81%20assets/logos/index.md)
- [Diagrams](https://github.com/CProject-io/LandingDocs/blob/main/%F0%9F%93%81%20assets/diagrams/index.md)

## 📁 Templates (`/templates`)

- [Issue Template](https://github.com/CProject-io/LandingDocs/blob/main/%F0%9F%93%81%20templates/issue_template.md)
- [Pull Request Template](https://github.com/CProject-io/LandingDocs/blob/main/%F0%9F%93%81%20templates/pull_request_template.md)

## 📁 Scripts (`/scripts`)

- [Scripts](https://github.com/CProject-io/LandingDocs/blob/main/%F0%9F%93%81%20scripts/index.md)


## 🤝 Get Involved!
**Start with the [open tasks](https://github.com/CProject-io/nodo/blob/main/CONTRIBUTING.md) and the [experiments](https://github.com/CProject-io/nodo/blob/main/experiments/README.md).** The simulations run on any computer.

We invite developers, researchers, and enthusiasts to join us in building a more sustainable and decentralized future. Whether through code, documentation, or community engagement, your contribution is valuable to C-Project.

🌐 **Visit our website:** [C-Project](https://cproject-io.github.io/landingpage/)  
💬 **Join the discussion:** [GitHub Discussions](https://github.com/orgs/CProject-io/discussions)  

Thank you for being part of this journey!

---
🚀 Together, let's explore, design and develop a decentralized digital infrastructure!

Released under the [MIT License](https://github.com/CProject-io/LandingDocs/blob/main/LICENSE).

[← Back to Landing Page](https://cproject-io.github.io/landingpage/)


