# SmartRail ZW

Smart fare-collection and payment platform for Zimbabwe's national railway
programme (NRZ). Inspired by Taiwan's EasyCard AFC, re-engineered for Zimbabwe:
**mobile-money-centric, offline-first, power-resilient, dual-currency (USD + ZiG).**

> **Status:** Planning / Phase 0. This repo currently holds architecture and
> decision records under [`docs/`](docs/). No application code yet.

## The idea in one line

A single closed-loop smart card lets a rider tap-and-go on commuter lines *and*
carry a reserved-seat ticket for intercity trains — working even with no
connectivity and no power at the central system — topped up by EcoCash, OneMoney,
cash, or card.

## Why card-first

The stored-value card is the only payment rail that works with **zero connectivity
and zero central power**. The card itself is the cryptographically protected source
of truth for its balance. Mobile money, the QR app, and EMV are online convenience
layers on top of a system that already works in a tunnel during load-shedding.

## Where to start reading

| Doc | What it covers |
|---|---|
| [docs/architecture/system-overview.md](docs/architecture/system-overview.md) | Full 4-layer architecture, software + hardware bill of components, rollout phases |
| [docs/architecture/closed-loop-card-core.md](docs/architecture/closed-loop-card-core.md) | Deep dive on the card, on-card data model, key hierarchy, offline tap flow, store-and-forward, action lists |
| [docs/decisions/0001-card-first-scope.md](docs/decisions/0001-card-first-scope.md) | The locked scope + card-first decisions |
| [CLAUDE.md](CLAUDE.md) | Conventions, non-negotiables, glossary for contributors and AI sessions |

## Locked decisions

- **Scope:** intercity (reserved-seat) **and** commuter (tap-on/tap-off) on one card.
- **Primary rail:** closed-loop stored-value smart card first.
- **Currency:** dual USD + ZiG, behind config (policy decision, not code).
- **Offline-first** with store-and-forward; **mobile money** as the #1 top-up channel.

## Roadmap (high level)

- **Phase 0** — requirements, regulatory engagement (RBZ/POTRAZ), build-vs-buy, security architecture.
- **Phase 1** — pilot: 2–3 stations + one route. Card + mobile-money top-up + QR app.
- **Phase 2** — core network rollout, conductor handhelds, EMV + ZimSwitch.
- **Phase 3** — concessions, multi-modal extension (buses/kombis), analytics.
