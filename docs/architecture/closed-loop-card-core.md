# Closed-Loop Card & Offline Fare Collection (Core)

The current design focus. The stored-value card is the only rail that works with
**zero connectivity and zero central power** — the card is the cryptographically
protected source of truth for its own balance. Every other payment method is an
online convenience layer on top of this.

## 1. Card technology: MIFARE DESFire EV3

| Requirement | Why DESFire EV3 |
|---|---|
| Offline value the card enforces itself | Native **value files** with atomic credit/debit; balance can't go negative |
| Anti-clone | **AES-128 per-card diversified keys**; cloning one card yields nothing reusable |
| Multiple uses on one card | Multi-application + multi-file: purse, intercity ticket, concessions coexist |
| Speed | <300 ms tap; meets gate throughput |
| Future multi-modal | Same card extends to buses/kombis via new applications |

Every reader pairs with a **SAM (Secure Access Module)** holding the keys, so keys
**never live in device software**. This is the single most important security decision.

## 2. On-card data model

One transit Application (AID) with these files:

```
RailCard Application (AID 0xF51200)
├── F00  Card profile        [Std data]    issue date, card class, concessions, base currency
├── F01  Purse (USD)         [Value file]  stored value; debit-key + credit-key protected
├── F02  Purse (ZiG)         [Value file]  second-currency purse
├── F03  Entry state         [Backup data] last entry: station, line, time, fare-table version, dir
├── F04  Transaction log     [Cyclic, 10]  last 10 taps — anti-passback, disputes, audit
├── F05  Entitlements        [Cyclic, 4]   intercity tickets: train, date, seat, window, status
└── F06  Counters/version    [Std data]    fare-table version, action-list pointer, anti-passback seq
```

The **debit key** is held in gate SAMs (gates take money). The **credit/load key** is
held **only** in top-up-device SAMs — a compromised gate can never add value.

## 3. Key hierarchy

```
Master Issuer Key (in HSM, never leaves data center, key ceremony)
        │  diversify by card UID
        ▼
 Per-card keys ──┬── App master key   (admin/issuance only)
                 ├── Debit key        (gate SAMs)
                 ├── Credit/load key  (top-up SAMs only)
                 └── Read/log key     (inspector handhelds)
```

Compromising a reader exposes at most its revocable SAM, never the issuer master.

## 4. Two fare models on one card

**Commuter — tap-on / tap-off (pay-as-you-go):**
- *Entry:* read card, write `F03` entry-state, log `F04`, open. No money taken yet.
- *Exit:* read `F03`, compute `fare = f(entry, exit, time-of-day, concession, currency)`,
  atomically debit purse, clear `F03`, log, open.

**Intercity — reserved seat (pre-paid):**
- Ticket bought in advance → entitlement token loaded to `F05` via the action list (§7).
- *At origin:* validate token = correct train + date + boarding window + status UNUSED →
  mark USED, open. No purse debit (already paid).
- *At destination:* validate + clear. Over-ride past booked destination → charge
  difference from purse (PAYG fallback).

One card, both behaviors, decided by what the gate finds on it.

## 5. Offline tap transaction flow

```
RIDER          GATE READER + SAM                 CARD (DESFire)
  │  tap ──────────►│                                  │
  │                 │ 1. select AID, mutual auth ─────►│  (SAM ↔ card, AES)
  │                 │◄──────── authenticated ──────────│
  │                 │ 2. read F03 entry-state, F06 ───►│
  │                 │◄──────── data ───────────────────│
  │                 │ 3. check deny-list (cached)      │
  │                 │ 4. entry or exit?                │
  │                 │    ENTRY → write F03, log F04    │
  │                 │    EXIT  → calc fare,            │
  │                 │            DEBIT purse (atomic) ►│  balance ≥ 0 enforced on-card
  │                 │            clear F03, log F04    │
  │                 │◄──────── committed ──────────────│
  │  ◄── open ──────│ 5. queue signed txn for sync     │
  │  (~250ms)       │                                   │
```

Steps 1–5 happen on the device, **offline**. Central is never in the tap path.

## 6. Offline integrity rules (anti-fraud core)

- **Card-enforced balance** — DESFire value-file debit is atomic and refuses to drop
  below the configured floor; you physically cannot double-spend on-card value.
- **SAM-signed records** — each tap is signed; central rejects anything not validly signed.
- **Anti-passback** — `F03` + monotonic sequence in `F06` block tap-in-twice / shared-card abuse.
- **Unfinished-journey rule** — exit with no valid entry (or entry with no exit) →
  configured max/penalty fare, reconciled later.
- **Deny-list (hotlist)** — lost/stolen/fraud UIDs pushed to every device, cached, checked every tap.
- **Offline caps** — max stored value, max consecutive offline days before a card must
  see an online device, max offline txns per device before forced sync. Caps bound blast radius.
- **Clone detection** — central flags same UID + sequence in two places / out-of-order → auto-hotlist.

## 7. Store-and-forward + the action list

**Up (taps → money):**
```
Reader ──signed txns──► Station Control Unit ──batched──► Central Clearing House
        (every tap)        (buffers, dedups)      (reconcile + settle)
```

**Down (the action list — how online top-ups reach an offline plastic card):**
```
1. Rider pays via EcoCash in app   → money confirmed at gateway
2. Central creates a PENDING LOAD action keyed to card UID
3. Action list (UID → pending op) pushed to ALL readers/kiosks
4. Card taps ANY device → device applies credit (load-key SAM), confirms to central
5. Central marks action COMPLETE, removes from the list
```

Makes top-ups feel instant while staying robust offline. Same mechanism delivers
intercity entitlements and forced card updates. Operations must be **idempotent** and
keyed so a card tapping two devices before sync can't double-apply.

## 8. Reconciliation & settlement

Central re-derives expected balances from the signed txn stream and reconciles against
device batches; gaps/anomalies raise alerts. Settlement nets card-purse spend (internal
float), mobile-money top-ups (settle with operators), and EMV (later). Daily close per
station + per device; signed audit trail end-to-end for RBZ/auditors.

## 9. Top-up / value-load

| Channel | Flow |
|---|---|
| Mobile money (primary) | App/USSD pay → pending-load action → applied on next tap (§7) |
| Cash at TVM/kiosk | Insert cash → load-key SAM → credit applied immediately on the spot |
| Staffed window | Assisted; same as kiosk |
| Auto-reload | Balance < threshold → standing mobile-money debit → pending-load |

## 10. Dual currency on the card

Two purses (`F01` USD, `F02` ZiG); profile sets preferred currency. Fare engine prices
each journey in the rider's chosen currency; if short, configurable rule draws from the
other purse at the day's FX rate. **Policy flag:** holding value primarily in USD
protects riders from ZiG volatility — a political/regulatory decision, isolated to
config, NOT code.

## 11. Concessions

Concession flags in `F00`, set at issuance with proof. Fare engine applies discount at
calc time — works offline because the entitlement is on the card. Time-boxed (e.g.
student valid until graduation) and revocable via action list.

## 12. Failure modes handled by design

| Scenario | Handling |
|---|---|
| Exit tapped, never tapped in | Max-fare/penalty rule, reconciled |
| Power dies mid-transaction | DESFire commit is atomic; `F03` backup file rolls back |
| Reader offline for days | Buffers locally, syncs on reconnect; offline caps bound exposure |
| Clock drift on device | NTP when online; bounded tolerance; central is timestamp authority for disputes |
| Lost card | Hotlist + (registered cards) balance transfer to replacement via central ledger |
| Cloned card | Sequence-counter + UID anomaly detection → auto-hotlist |

## 13. Device-side software stack

Embedded Linux (secure boot, watchdog) · **tap service** (the §5 state machine) talking
to NFC reader + SAM · encrypted local store (SQLite/RocksDB) for txn buffer, fare table,
deny-list, action list · sync agent (mTLS, retry/backoff, dedup) · health/telemetry
beacon · signed OTA update channel.

## 14. Build vs buy (this component)

**Buy:** cards, readers, SAMs, gate mechanics, DESFire/SAM SDK, HSM — don't reinvent card crypto.
**Build:** the fare engine (dual-currency hybrid intercity/commuter), action-list/clearing
service, reconciliation, device tap-service orchestration. That's the IP.

## 15. Open design threads (next deep dives)

1. **Fare engine spec** — rule model for hybrid intercity+commuter, dual currency, concessions, peak/off-peak.
2. **Action-list / clearing-house service** — protocol, data model, idempotency/dedup.
3. **Security threat model** — full STRIDE on the offline gap, SAM/key lifecycle, deny-list propagation guarantees.
4. **Pilot BOM + exact on-card byte layout** — DESFire file definitions + hardware shopping list for the 2–3 station pilot.
