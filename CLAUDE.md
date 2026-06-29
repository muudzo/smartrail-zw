# CLAUDE.md — SmartRail ZW

Guidance for any Claude session working in this repo. Read this first.

## What this is

**SmartRail ZW** is the smart fare-collection and payment platform for Zimbabwe's
national railway programme (operator: NRZ — National Railways of Zimbabwe). It is
modelled on Taiwan's EasyCard/iPASS automated fare collection (AFC) but
re-engineered for Zimbabwe: mobile-money-centric, offline-first, power-resilient,
and dual-currency.

**Status:** Planning / pre-implementation (Phase 0). No application code yet — the
repo currently holds architecture and decision records under `docs/`.

## Locked product decisions

These were decided with the project owner and should be treated as fixed unless
explicitly revisited (see `docs/decisions/`):

1. **Scope:** BOTH intercity/long-distance (reserved-seat) AND urban/commuter
   (tap-on/tap-off) — one card serves both models.
2. **Primary rail:** **Closed-loop stored-value smart card first.** It is the only
   rail that works with zero connectivity and zero central power, and it is the
   source of truth for its own balance. Everything else (mobile money, QR app,
   EMV) is an online convenience layer on top of it.
3. **Dual currency:** USD + ZiG, isolated behind config so currency policy is a
   business/regulatory decision, not a code change.
4. **Offline-first:** any revenue device must complete a valid transaction with the
   central system unreachable, then sync (store-and-forward).
5. **Mobile money** (EcoCash, OneMoney, InnBucks, Omari) is the #1 top-up/payment
   channel for riders, layered on the card via the action-list mechanism.

## Architecture at a glance

Four layers (full detail in `docs/architecture/system-overview.md`):

- **L1 Rider credential** — smart card (MIFARE DESFire EV3) · phone (QR/NFC) · EMV later
- **L2 Edge devices** — fare gates, validators, TVMs, top-up kiosks, conductor handhelds; all run offline with cached fare tables, deny-list, and action list
- **L3 Station Control Unit (SCU)** — per-station server, aggregates taps, store-and-forward
- **L4 Central Clearing House / Back Office** — fare engine, settlement, card management, action-list service, reporting, APIs (primary DC + DR site)

The card core (the current design focus) is fully specified in
`docs/architecture/closed-loop-card-core.md`.

## Non-negotiables (security & compliance)

- **SAM (Secure Access Module) in every reader.** Card master keys live in the HSM
  and in SAMs only — NEVER in device software or source code.
- **Per-card diversified AES keys** (DESFire). Debit key in gate SAMs; credit/load
  key in top-up SAMs only; issuer master never leaves the HSM.
- **No secrets in the repo.** No card keys, PANs, mobile-money credentials, tokens.
  Use env/secret manager; validate presence at startup.
- **PCI-DSS** scope for any open-loop/EMV work; tokenize, never store PANs cleartext.
- **Cyber and Data Protection Act (2021)** — minimize PII, encrypt at rest/in transit.
- **RBZ National Payment Systems Act** + **POTRAZ** (USSD/SMS) — regulatory
  registration required before go-live; keep a signed end-to-end audit trail.
- Every offline transaction must be **SAM-signed** and reconciled centrally.

## Coding conventions

Follows the owner's global ECC rules. Highlights that bite hardest here:

- **Immutability** — return new objects, never mutate in place.
- **Many small, focused files** (200–400 lines typical, 800 hard max). Organize by
  feature/domain, not by type.
- **Explicit error handling** at every boundary; never swallow errors. Validate all
  external input with schema-based validation.
- **No magic numbers** — fare caps, offline limits, timeouts are named config.
- **Testing:** TDD, 80% minimum coverage. Unit + integration + E2E for critical
  flows. Money math and fare calculation MUST have exhaustive unit tests.
- **Commits:** `<type>: <description>` (feat, fix, refactor, docs, test, chore,
  perf, ci). Attribution is disabled per the owner's global setting — do not add
  co-author trailers. Commit/push only when asked.

## Proposed stack (provisional — confirm in Phase 0, not yet committed)

- **Backend services:** strongly-typed, reliability-first — TypeScript (NestJS) or Go.
- **Rider app:** Flutter (Android-heavy market; flutter tooling available).
- **Device tap-service:** embedded Linux, native/Rust or Go for the tap state machine.
- **Data:** Postgres (ledger/clearing) + an embedded store (SQLite/RocksDB) on devices.
- **Crypto:** vendor DESFire/SAM SDK + HSM. Do NOT hand-roll card crypto.

Until the stack is confirmed, treat the above as direction, not gospel. Update this
section and add an ADR when it's decided.

## Domain glossary

- **AFC** — Automated Fare Collection.
- **SAM** — Secure Access Module; tamper-resistant chip in a reader holding keys.
- **DESFire EV3** — the contactless smart card chip; native value files + AES.
- **Purse / value file** — on-card stored balance the card debits atomically.
- **Action list** — central list of pending per-card operations (top-ups,
  entitlements, updates) pushed to all devices and applied on the card's next tap.
  This is how online top-ups reach an offline plastic card.
- **Deny-list / hotlist** — UIDs of lost/stolen/fraud cards, cached on every device.
- **Anti-passback** — on-card entry state preventing tap-in-twice / shared-card abuse.
- **Entitlement** — an on-card intercity ticket token (train, date, seat, window).
- **Store-and-forward** — devices buffer signed transactions and sync when online.
- **SCU** — Station Control Unit.
- **ABT** — Account-Based Ticketing (fare calculated in the cloud; used for the
  phone/QR path; the card path is card-centric for offline resilience).

## Repo layout

```
docs/
  architecture/
    system-overview.md          # 4-layer architecture, components, hardware
    closed-loop-card-core.md    # the card-first deep dive (current focus)
  decisions/
    0001-card-first-scope.md    # ADR: scope + card-first + dual-currency
CLAUDE.md
README.md
```

## Working agreements for Claude

- Persist meaningful design decisions as ADRs in `docs/decisions/` (sequential ids).
- Keep `docs/architecture/` as the living source of truth; update it when designs change.
- Flag any currency/FX policy choice to the human — it is political/regulatory, not technical.
- When implementation starts, scaffold by feature/domain and write tests first.
