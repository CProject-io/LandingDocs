# Proof of Generation (PoG)

> **Status: design proposal.** This document describes intended behavior, not implemented software. See the [current status](https://github.com/CProject-io/LandingDocs#-current-status).

> **Design change, December 2026.** PoG was first proposed as the network's consensus mechanism, with rewards and votes proportional to generated energy. That is no longer the proposal. The reasons are explained [below](#why-the-design-changed).

## What is Proof of Generation?

Proof of Generation is C-Project's proposed way to **recognize nodes that run on their own renewable energy**. It is a set of measurements and checks that make false generation reports harder.

| PoG is | PoG is not |
|---|---|
| A record of the energy a node reports, and how plausible it is | A consensus mechanism |
| A possible small, capped extra for nodes with plausible generation | The main source of rewards |
| A research area with public experiments | A guarantee that the energy is renewable |

## How the Economy Would Work

1. **Nodes are paid for services the network can verify:** storage, computation and guaranteed bandwidth. Basic transport across the mesh stays free (see [Node OS and the Parallel Network](os-and-parallel-network.md)).
2. **Generation can add a small extra, with a cap per node.** The cap starts at zero. It can only rise once there is a meter that is hard to copy or tamper with.
3. **Generation gives no votes and no right to validate blocks.** Block security relies on an established consensus mechanism, still to be selected (see [Architecture](architecture.md)).

Each paid service needs its own proof, because services can be faked too. Those proofs have not been designed yet. Who would pay for these services, and how much, is also an open question.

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

A node that provides a real service on grid power does not meet the project's environmental goal, but it does not break the network's economy. A node paid only for reported energy could.

## What Has Not Changed

- Nodes are physical, open source and designed to run on their own renewable energy.
- Each node runs the C-Project OS and is a node of C-Project's own blockchain.
- The physical infrastructure supports the internal economy, now through the services it provides.
- Validating generation remains an important line of research.

## Next Steps

- Build the first curve tracer and compare the simulations with a real panel.
- Define which services the network can verify, and how.
- Find out who would pay for them.
- Run a small pilot with known participants and no rewards of monetary value.
