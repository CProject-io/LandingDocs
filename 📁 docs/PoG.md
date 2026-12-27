# Proof of Generation (PoG)

> **Status: design proposal.** This document describes intended behavior, not implemented software. See the [current status](https://github.com/CProject-io/LandingDocs#-current-status).

> **Design change, December 2026.** PoG was first proposed as the network's consensus mechanism, with rewards and votes proportional to generated energy. That is no longer the proposal. We then proposed paying nodes mainly for services; that is now only one possibility. The reasons for dropping PoG as consensus are explained [below](#why-the-design-changed).

## What is Proof of Generation?

Proof of Generation is C-Project's proposed way to **recognize nodes that run on their own renewable energy**. It is a set of measurements and checks that make false generation reports harder.

This matters because self-sustaining nodes are fundamental to C-Project. A node with its own energy can keep working when the power grid fails or is cut off, which helps the network resist censorship.

| PoG is | PoG is not |
|---|---|
| A record of the energy a node reports, and how plausible it is | A consensus mechanism |
| A way to help members see which nodes appear to be self-sustaining | A way to earn votes or validate blocks |
| A research area with public experiments | A guarantee that the energy is renewable |

## How It Relates to the Economy

1. **Generation gives no votes and no right to validate blocks.** Block security relies on an established consensus mechanism, still to be selected (see [Architecture](architecture.md)).
2. **Generation earns no reward for now.** That could only change once there is a meter that is hard to copy or tamper with.
3. **How the network covers its costs is an open question.** Paid services, such as storage, are one possibility. Each would need its own proof, because services can be faked too. Basic transport across the mesh stays free (see [Node OS and the Parallel Network](os-and-parallel-network.md)).

## How the Checks Would Work

1. **Measurement:** sensors in the node measure the energy it produces and consumes.
2. **Electrical behavior:** the meter sweeps the source's current-voltage curve and checks whether it behaves like a solar panel.
3. **Comparison with real light:** changes in the panel's current are compared with an independent reference nearby, ideally one the operator does not control.
4. **Context:** reports are compared with the generator's specifications and weather data.
5. **Physical inspection:** in a pilot, project members know the participants and visit the nodes.

A failed check means "needs review", not proof of fraud. In simulation, the curve check flagged about 5% of honest panels.

## Why the Design Changed

An operator controls the sensor and whatever is connected to it. Our own work, so far only simulations and cost estimates, points to these limits:

- **A cheap imitation passes the curve check.** A current source with a string of diodes behaves almost like a panel ([experiment 1](https://github.com/CProject-io/nodo/tree/main/experiments/validador-curva-iv)).
- **Copying the local light passes the second check.** That check also needs a reference within about 50 to 200 meters ([experiment 2](https://github.com/CProject-io/nodo/blob/main/experiments/validador-curva-iv/SEGUNDA_SENAL.md)).
- **A fake node costs less than a new honest one.** It does not need a panel, a battery or a computer. Paying per reported kWh cannot fund new honest nodes and deter fakes at the same time ([cost model](https://github.com/CProject-io/nodo/tree/main/experiments/economia-nodo-falso)).
- **If identity is only a software key, one computer can invent thousands of nodes.** If generation gave votes, that could be enough to control the network.

A node that really relays messages but uses grid power misses the self-sustaining goal, yet it still helps the network. A node paid only for reported energy could take money without contributing anything.

## What Has Not Changed

- Nodes are physical, open source and designed to run on their own renewable energy.
- Each node runs the C-Project OS and is a node of C-Project's own blockchain.
- The network is meant to carry communication and the exchange of value.
- Validating generation remains an important line of research.

## Next Steps

- Build the first curve tracer and compare the simulations with a real panel.
- Measure how long a real node can run on its own energy.
- Explore other ways to check that a node is self-sustaining.
- Run a small pilot with known participants and no rewards of monetary value.
