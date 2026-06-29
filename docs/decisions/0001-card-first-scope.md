# ADR 0001 — Scope, card-first rail, and dual currency

- **Status:** Accepted
- **Date:** 2026-06-29
- **Deciders:** Project owner + Claude

## Context

Zimbabwe's national railway programme needs a fare-payment platform. Reference model
is Taiwan's EasyCard/iPASS AFC. Key local realities: mobile-money dominance, low bank
penetration, patchy connectivity, load-shedding, and dual-currency (USD + ZiG) with FX
volatility.

## Decisions

1. **Scope = both intercity (reserved-seat) and urban/commuter (tap-on/tap-off).**
   One smart card serves both fare models. Rationale: a national programme spans both
   service types; building one credential for both avoids fragmentation.

2. **Primary rail = closed-loop stored-value smart card (DESFire EV3), card-first.**
   Rationale: it is the only rail that works with zero connectivity and zero central
   power, and the card is the cryptographically protected source of truth for its own
   balance. Mobile money, QR app, and EMV are online convenience layers on top of it.

3. **Dual currency (USD + ZiG) isolated behind config.** Currency/FX policy (e.g.
   whether to hold value primarily in USD to shield riders from ZiG volatility) is a
   business/regulatory decision, not a code change.

4. **Offline-first with store-and-forward** is mandatory for every revenue device.

5. **Mobile money** (EcoCash, OneMoney, InnBucks, Omari) is the #1 top-up/payment
   channel, layered onto the card via the action-list mechanism.

## Consequences

- The card core (data model, key hierarchy, offline tap flow, store-and-forward,
  action list) is the first thing to design and build. See
  `../architecture/closed-loop-card-core.md`.
- Requires SAMs in every reader and an HSM centrally; card crypto is bought, not built.
- Reconciliation and offline-fraud handling must be designed in from day one.
- A hybrid ticketing model (card-centric offline + account-based online) is adopted.

## Alternatives considered

- **Mobile-money-first / QR-only:** rejected as primary because it fails during
  connectivity/power outages, which are common. Retained as the leading *online* rail.
- **Open-loop EMV-first (tap bank card):** rejected as primary due to low card
  penetration and PCI scope; planned for a later phase via ZimSwitch + EMV.
- **Pure account-based ticketing (ABT):** rejected as the sole model because it needs
  reliable connectivity at the gate; adopted only for the phone/QR/EMV path.
