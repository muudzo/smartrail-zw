# System Overview

SmartRail ZW — smart fare collection for Zimbabwe's national railway (NRZ).
Reference model: Taiwan EasyCard/iPASS AFC, adapted to Zimbabwe's realities.

## Design constraints that shape everything

| Taiwan reality | Zimbabwe reality → design change |
|---|---|
| Universal banking, EMV cards | Low bank penetration, **mobile money dominant** (EcoCash, OneMoney, InnBucks, Omari) → mobile money is the #1 rail |
| Always-on fiber to every gate | Patchy connectivity → **offline-first gates with store-and-forward** |
| Stable grid | Load-shedding → **UPS + solar/battery** at every station and on-board |
| Single currency (TWD) | **Dual currency USD + ZiG**, FX volatility → currency-aware fare engine |
| Dense urban metro | Mostly **intercity reserved-seat** + some commuter → hybrid fare model |

## Four-layer architecture

```
L4  CENTRAL CLEARING & BACK OFFICE (data center + DR site)
      fare engine · settlement · card mgmt · action-list · reporting · APIs
            ▲ VPN over fiber / 4G failover ▲
L3  STATION CONTROL UNIT (per station)        PAYMENT GATEWAY LAYER
      aggregates taps, store-and-forward       mobile money · ZimSwitch · banks · EMV
            ▲
L2  EDGE DEVICES
      fare gates · validators · TVMs · top-up kiosks · conductor handhelds
      (all run offline with cached fare tables, deny-list, action list)
            ▲ contactless tap / QR scan
L1  RIDER CREDENTIAL
      smart card · phone (QR/NFC) · EMV bank card
```

**Hybrid ticketing model:** card path is **card-centric** (offline source of truth);
phone/QR/EMV path is **account-based (ABT)** (fare computed in the cloud when
connected). Resilience + modern UX together.

## Payment methods

1. **Closed-loop stored-value card** (RailCard) — offline, fastest, best for unbanked. *Primary.*
2. **Mobile money** — EcoCash/OneMoney/InnBucks/Omari for top-ups and QR fare payment. *#1 rail for ZW.*
3. **QR ticketing in the app** — buy intercity reserved seats, show QR at gate/conductor.
4. **Open-loop EMV contactless** — Visa/Mastercard + **ZimSwitch** for domestic interop.
5. **USSD fallback** — buy/top-up from feature phones.
6. **Cash** — at TVMs / staffed windows, converted to card/QR value.

## Software components

- **Fare engine** — distance/zone/flat, peak/off-peak, concessions, dual-currency + FX rounding.
- **Card Management System** — issuance, hotlist, balance ledger, anti-passback.
- **Clearing & settlement** — taps → money; settles with mobile-money operators, banks, ZimSwitch.
- **Action-list service** — delivers online top-ups/entitlements/updates to offline cards.
- **Payment gateway integration** — one layer fronting EcoCash, OneMoney, ZimSwitch, EMV acquirer.
- **ABT service** — cloud fare calc for app/QR/EMV.
- **Rider apps** — iOS/Android (Flutter) + USSD/web for feature phones.
- **Inspector/conductor app** — offline validate + on-board sales.
- **Ops dashboards** — gate health, revenue, passenger counts, fraud alerts.
- **Integration APIs** — NRZ scheduling/seat-reservation, ERP/accounting, govt reporting.

## Hardware bill of components

**Per station**
- Fare gates (flap-barrier/tripod) with contactless + QR readers; wide-aisle accessible gate.
- Standalone pole validators for open/ungated platforms and small halts.
- Ticket Vending Machines (cash + mobile money + card; issue/encode cards & QR).
- Add-value / top-up kiosks.
- Station Control Unit (ruggedized local server, store-and-forward).
- Staffed counter POS; card issuance/personalization station.
- Networking: fiber router + 4G/LTE failover router, managed switch, site-to-site VPN.
- Power: UPS for gate line + SCU; solar+battery for remote validators; generator backup.
- Optional CCTV at gates for fare-evasion evidence.

**On-board**
- Handheld validators (battery, 4G/Wi-Fi, thermal printer) for conductors (intercity).
- Carriage-mounted validators for tap-on/tap-off commuter lines.

**Central**
- Primary data center + DR site; DB cluster; **HSM** for key management; monitoring.

**Cards**
- MIFARE DESFire EV3 contactless smart cards; NFC-phone and printed-QR support.

## Security & compliance summary

PCI-DSS (open-loop) · HSM + key ceremony · per-card diversified DESFire keys ·
Cyber and Data Protection Act 2021 · RBZ National Payment Systems Act · POTRAZ
(USSD/SMS) · signed offline transactions reconciled centrally · hotlist + anti-passback
+ velocity checks. See `closed-loop-card-core.md` for the offline threat handling.

## Connectivity & power resilience

Store-and-forward everywhere · dual-WAN (fiber + LTE) auto-failover · every revenue
device on UPS · remote units solar+battery · gates fail to a defined safe state
(usually fail-open for evacuation/safety).

## Rollout phases

- **Phase 0 (2–3 mo)** — requirements with NRZ + RBZ, build-vs-buy, reference sites, security architecture, regulatory engagement.
- **Phase 1 (3–4 mo)** — pilot: 2–3 stations + one route. Card + mobile-money top-up + QR app. Prove offline gates + settlement.
- **Phase 2** — core corridors: gates/validators, conductor handhelds, EMV + ZimSwitch.
- **Phase 3** — concessions, multi-modal extension (buses/kombis), analytics, demand pricing.

## Build vs buy

**Buy:** AFC gate hardware, readers, SAMs, cards, DESFire/SAM SDK, HSM — don't reinvent card crypto.
**Build:** mobile-money integration, rider app, dual-currency hybrid fare engine,
action-list/clearing service, NRZ/govt integration. That's the Zimbabwe-specific IP.

## Top risks

Mobile-money integration reliability/fees · offline reconciliation fraud (design in
from day one) · FX/currency policy (can turn political) · power/connectivity in rural
sections · procurement governance on a national programme (insist on open standards to
avoid vendor lock-in).
