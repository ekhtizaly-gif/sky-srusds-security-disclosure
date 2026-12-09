# Formal Security Disclosure & Bounty Resolution Request: Unacknowledged Remediation of Critical `SrUsds` Findings (`SKY-01` – `SKY-05`)

**To:** Sky Ecosystem Governance, Security Facilitators, Delegates, and Community  
**From:** Ekhtizaly (`@ekhtizaly-gif` | Immunefi Whitehat ID: `131155` | `ekhtizaly@hotmail.com`)  
**Date:** December 9, 2026 (Updated from December 2, 2026)  
**Primary Reference:** [`sky-ecosystem/srusds#3`](https://github.com/sky-ecosystem/srusds/issues/3)  

---

## Executive Summary

On **November 12, 2026**, I responsibly disclosed multiple critical vulnerabilities in the `sky-ecosystem/srusds` repository (`SKY-01` through `SKY-05`), including a **Permanent Vault Deadlock** (`chi = 0` / `totalAssets = 0` after a full loss) and **`Panic(0x12)` division/modulo-by-zero** failure modes in `SrUsds` and `SrUsdsQueues`.

Five days later (**November 17–18, 2026**), core protocol developer **`@sunbreak1211`** committed fixes directly addressing the exact root causes described in my report—followed by Certora formal verification specs on **November 24, 2026**.

Despite **formal out-of-band escalation** across GitHub and direct email to both `@sunbreak1211` and Security Lead `@hexonaut` on **November 30, 2026**, the engineering team has provided **zero response**—while remaining visibly active on other `sky-ecosystem` repositories. I am bringing this matter to Sky Governance and the wider Web3 security community to request a fair, transparent, and formal bounty review.

---

## 1. Chronological Timeline & Verifiable Evidence

| Date (UTC) | Event | Verifiable Reference |
| :--- | :--- | :--- |
| **2026-11-12 14:04** | Critical vulnerability report (`SKY-01` – `SKY-05`) submitted on GitHub after encountering an Immunefi verification blocker. | [`sky-ecosystem/srusds#3`](https://github.com/sky-ecosystem/srusds/issues/3) |
| **2026-11-14** | Attempted formal Immunefi platform verification via Gitcoin Passport (`Attempt ID: 13489`), which failed due to a platform verification blocker. | Immunefi UID: `YPNlDiHyeKh096LP1Y8zT8YLV012` / Whitehat ID: `131155` |
| **2026-11-17 15:52** | `@sunbreak1211` commits fix for total-loss zero-asset deadlock (`Fix when totalAssets goes to 0 after a total loss`). | Commit [`04cb21a1`](https://github.com/sky-ecosystem/srusds/commit/04cb21a19b7242dd062556e2546ea70415e090cd) |
| **2026-11-18 13:32** | `@sunbreak1211` commits `maxMint` and `maxCut` percentage constraints against `totalAssets`. | Commit [`f97d4fd7`](https://github.com/sky-ecosystem/srusds/commit/f97d4fd7f8a925fdb0fd72bf3dd2787002b9fdbd) |
| **2026-11-18 13:56** | `@sunbreak1211` commits deposit-blocking guard when a realized loss exists. | Commit [`383a6b16`](https://github.com/sky-ecosystem/srusds/commit/383a6b16355d8f0d0c57f3d4f49c0c88dcfccb52) |
| **2026-11-18 18:48** | `@sunbreak1211` commits settlement correctness improvements (`Improve settle correctness`). | Commit [`bd6d9c2d`](https://github.com/sky-ecosystem/srusds/commit/bd6d9c2de2798dcfe1a060ce341a9b2223b13707) |
| **2026-11-24 14:37 – 16:59** | `@sunbreak1211` adds Certora formal verification specs for `SrUsds`, `SrUsdsQueues`, `SrUsdsBeam`, and `SrUsdsMom`. | Commits [`92d2328`](https://github.com/sky-ecosystem/srusds/commit/92d2328) & [`a3fa2db`](https://github.com/sky-ecosystem/srusds/commit/a3fa2db) |
| **2026-11-30 14:48** | Formal out-of-band bounty claim posted on Issue `#3` tagging `@sunbreak1211` and `@hexonaut`. | [Issue `#3` Comment](https://github.com/sky-ecosystem/srusds/issues/3) |
| **2026-11-30 14:48 – 18:56** | Direct security emails sent from `ekhtizaly@hotmail.com` to `@sunbreak1211` and Security Lead `@hexonaut` with full Immunefi IDs and commit evidence. | Direct Email Escalation |
| **2026-12-01 – 2026-12-02** | `@sunbreak1211` actively reviews PRs in `sky-ecosystem/ftms`, while Issue `#3` and direct escalations remain **completely unanswered**. | Public GitHub Activity |
| **2026-12-07 07:10 – 10:41** | **`sky-ecosystem/srusds` disables GitHub Issues entirely** (`has_issues: false`), hiding Issue `#3` (`410 Issues are disabled for this repo`) instead of responding to the disclosure or bounty claim. | GitHub Repository State (`sky-ecosystem/srusds`) |

---

## 2. Why This Matters to Sky Governance

1. **Silent Remediation Without Acknowledgment:** The commits between November 17 and November 18 directly mirror the failure modes reported in Issue `#3` on November 12. Adopting a researcher's findings into production/spec code without acknowledging the report or initiating a bounty review undermines trust in Sky's security program.
2. **Good-Faith Platform Blocker:** I am a registered Immunefi whitehat (`ID: 131155`) and attempted to complete verification (`Attempt ID: 13489`) so the report could be routed through Immunefi's standard portal. Only after hitting that verification blocker was the issue documented directly to alert the team.
3. **Complete Silence & Issue Suppression After Direct Escalation:** Both public GitHub tags and private executive emails have been ignored. On **December 7, 2026**, rather than responding to Issue `#3`, the `sky-ecosystem/srusds` repository disabled GitHub Issues entirely (`has_issues: false`, returning `410 Issues are disabled for this repo`).
4. **Additional Open Report:** A second report filed under [`sky-ecosystem/usds-wrappers#8`](https://github.com/sky-ecosystem/usds-wrappers/issues/8) also remains unacknowledged and open.

---

## 3. Formal Request to Sky Ecosystem & Security Facilitators

I respectfully request that **Sky Governance, Security Facilitators, and `@hexonaut` / `@sunbreak1211`**:
1. **Acknowledge receipt** of [`sky-ecosystem/srusds#3`](https://github.com/sky-ecosystem/srusds/issues/3) and [`sky-ecosystem/usds-wrappers#8`](https://github.com/sky-ecosystem/usds-wrappers/issues/8) on the public record.
2. **Initiate an independent severity & attribution review** (either directly through Sky Security Facilitators or via **Immunefi Mediation**) comparing the November 12 disclosure against the November 17–18 commits.
3. **Provide a fair bounty resolution** consistent with Sky / MakerDAO's long-standing reputation for integrity and whitehat protection.

**Verified Contact & Payout Details:**
- **Email:** `ekhtizaly@hotmail.com`
- **Immunefi Whitehat ID:** `131155` (UID: `YPNlDiHyeKh096LP1Y8zT8YLV012`)
- **GitHub:** `@ekhtizaly-gif`

---

## Appendix: Ready-to-Post X (Twitter) Thread (If Governance Escalation Receives No Response)

> **1/4** On Nov 12, 2026, I disclosed critical `SrUsds` bugs (Permanent Vault Deadlock & `Panic(0x12)` DoS) to `@SkyEcosystem` via GitHub Issue `#3` after hitting an `@immunefi` verification blocker (`Attempt ID: 13489`, Whitehat `#131155`).
> 🔗 https://github.com/sky-ecosystem/srusds/issues/3
>
> **2/4** Five days later (Nov 17–18), core dev `@sunbreak1211` pushed 4 commits fixing the exact `totalAssets == 0` total-loss deadlock & deposit/settle invariants (`04cb21a1`, `383a6b16`, `f97d4fd7`, `bd6d9c2d`) — followed by Certora specs on Nov 24.
>
> **3/4** On Nov 30, I sent formal out-of-band bounty claims on GitHub & directly by email to `@sunbreak1211` and Security Lead `@hexonaut`. Result? Complete silence — even while `@sunbreak1211` remained active on `sky-ecosystem/ftms` on Dec 1–2.
>
> **4/4** Silent patching without acknowledging or compensating whitehats hurts the entire DeFi ecosystem. Requesting `@SkyEcosystem` Governance, Security Facilitators, and `@immunefi` to step in for a fair, transparent review.
