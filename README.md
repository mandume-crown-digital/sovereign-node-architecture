# Sovereign Checkout Gateway

**Self-Hosted Settlement & Automated Delivery Infrastructure**

A closed-loop, self-hosted checkout and settlement gateway built on a hardened LEMP stack. It pairs regional EFT reference settlement with native Bitcoin (`bc1q`) settlement, and automatically triggers digital fulfillment the moment payment clears.

Engineered for high-ticket merchants, OTC desks, crypto brokers, and independent operators who want to eliminate 3–5% processor fees, chargeback vectors, and bank freezes.

---

## Core Architecture

- **Web/App Layer:** Hardened LEMP Stack (Ubuntu 24.04 LTS, Nginx, MySQL, PHP-FPM)
- **Checkout Gateway (`dpo_initiate.php`):** Generates unique EFT references and native `bc1q` settlement addresses per order
- **Automated Delivery (CIWS):** API-driven dispatch engine that delivers access keys, licenses, receipts, or digital products automatically upon verified settlement
- **Kernel-Locked Routing (`chattr +i`):** Core payment scripts locked at the Linux kernel level to prevent runtime tampering
- **Private Custody:** Settlement wallets stay under buyer control; optional 2-of-3 multisig transition documented

---

## Deployment Options

| Tier | Price | Scope |
|---|---|---|
| **Merchant / Solo Operator** | **$7,500 USD** | Single server, single domain deployment: checkout gateway, EFT reference + `bc1q` settlement, CIWS automated delivery, deployment runbook, root handoff |
| **OTC Desk / High-Volume Regional License** | **$20,000–$35,000 USD** | Customized deployment for high-volume OTC desks, cross-border SMEs, or white-label PSPs; optional annual maintenance & patch retainer |

**Go-live window:** 7 days from agreement. No 6-month bank compliance cycle.

---

## Repository Contents

- [`/runbook`](./runbook/deployment.md) — 5-step deployment protocol
- [`/security`](./security/threat_model.md) — Blast-radius isolation and correlated vulnerability analysis
- [`/custody`](./custody/key_chain.md) — Single-node custody state and 2-of-3 multisig transition plan

---

## Contact

**Mandume Crown Digital** — Windhoek, Namibia  
Email: ryanhauala@outlook.com  
Portal: https://mandumecrown.digital  
Phone: +264 81 481 9787
