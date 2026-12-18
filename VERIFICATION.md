# Verification record

This document reports only outcomes observed on the deployed StudioNet contract. An execution result is not treated as an on-chain witness unless the transaction is consensus-accepted and the state readback confirms it.

## Deployed contract

- **Contract:** `SLAIncidentWitness`
- **Network:** GenLayer StudioNet
- **Address:** `0xA100f6e0BEBcda7A3E5C6887F6b8569DD4C9ec85`
- **Deploy transaction:** [0x0166f193…4b3c6](https://explorer-studio.genlayer.com/tx/0x0166f193ce632fa477afeeb9e137d96ce3d945747d42d387582d1fc114b4c3b6)
- **Observed deploy result:** `FINALIZED`, consensus `Accepted`, GenVM `SUCCESS`.

## Consensus-accepted witness

| Service | Period | Result | Transaction |
|---|---|---|---|
| Git Operations | `2026-Q3` | `BREACH` | [0x396ab72d…66015e](https://explorer-studio.genlayer.com/tx/0x396ab72d80241af2ebd917ac85f52cb92cf22a20f13a81193b8bf85cbd66015e) |

The call used GitHub's public Online Services SLA and its July 2026 availability report:

- SLA: https://github.com/customer-terms/github-online-services-sla
- Incident report: https://github.blog/news-insights/company-news/github-availability-report-july-2026/
- SLA extraction: `99.9%` minimum uptime (`9990` basis points), calendar-quarter period, `Git Operations` covered, time-based measure.
- For `2026-Q3` (92 days), the allowance is `132,480 × (10,000 − 9,990) / 10,000 = 132.48` minutes.
- The report states a duration of 424 minutes, while its start/end timestamps imply 426 minutes. The contract recorded both, flagged `duration_conflict=true`, and used the conservative lower value, 424 minutes. That still exceeds the quarter's calculated allowance.
- The accepted report returned `BREACH` with reason `SINGLE_INCIDENT_EXCEEDS_PERIOD_ALLOWANCE`.

## State and history readback

After the accepted call, `get_state()` returned `witness_count=1`, `breach_count=1`, `history_count=1`, and `last_status=BREACH`; all other status counters were zero. `get_last_report()` and `get_history_entry(0)` returned the same stored report.

## Undetermined attempt — not a stored witness

A second call used the same sources and period with `service_feature="GitHub Copilot"`. Its receipt is [0x7bddc22e…ae3abee](https://explorer-studio.genlayer.com/tx/0x7bddc22e6149a093e9c2cf3e967dfcf0c014ef4d8179a3cc7b8d5b2eaae3abee). The receipt shows `FINALIZED` and GenVM `SUCCESS`, but the explorer's **Consensus Result is `Undetermined`**. Its execution output contained `INSUFFICIENT_EVIDENCE` and `service_coverage=UNKNOWN`; the subsequent state read remained at one witness and one history entry. This attempt is therefore **not** counted as an accepted `INSUFFICIENT_EVIDENCE` witness.

The attempt also showed a timestamp-format limitation: the extraction returned timestamps with seconds and a `Z` suffix, while this contract version's duration parser expects `YYYY-MM-DDTHH:MM`. Because service coverage was unknown, the report returned before computing a duration. Broader timestamp-format handling has not been verified.

## Coverage limits

- **Observed and stored on-chain:** one consensus-accepted `BREACH` result; state counters, latest report, and history entry readback.
- **Not observed as accepted, stored outcomes:** `NO_BREACH`, `INSUFFICIENT_EVIDENCE`, and `SOURCE_UNAVAILABLE`.
- `NO_BREACH` requires complete evidence for the entire SLA period; a single short incident cannot establish that the quarter complied.
- The result is a classification from public SLA and incident text, not legal advice or a determination of any customer's service-credit eligibility. Customer-specific terms, monitoring data, account plan, and exclusions may affect eligibility.
