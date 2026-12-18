# SLAIncidentWitness

`SLAIncidentWitness` is a GenLayer Intelligent Contract that compares a public SLA with a public incident report. Validators independently extract normalized evidence, and deterministic contract logic checks whether a single qualifying incident is enough to exceed the SLA's time-based downtime allowance for a calendar quarter. Accepted reports and aggregate counters are stored on-chain.

> **Scope:** This is an evidence-screening demonstration, not legal advice or a determination that any customer is entitled to a service credit. Public reports do not establish a customer's plan, account-specific impact, complete quarter data, or all applicable exclusions.

## Repository layout

- [`contracts/sla_incident_witness.py`](contracts/sla_incident_witness.py) — deployed contract source.
- [`VERIFICATION.md`](VERIFICATION.md) — deployment receipt, accepted witness, state/history readback, and the undetermined attempt.

## How it works

Call `assess_incident(sla_url, incident_url, service_feature, period)` with public HTTPS sources, a service-feature label, and a quarter such as `2026-Q3`.

The contract fetches both pages inside a non-deterministic block, asks for a compact normalized evidence record, and requires exact agreement through `gl.eq_principle.strict_eq`. After consensus on the extracted facts, deterministic code checks coverage, time-based measurement, the SLA downtime definition, explicit exclusions, incident dates, and duration. It compares the conservative incident duration with the period's allowed downtime using integer arithmetic. A single event can prove a breach if it alone exceeds the full-period allowance; a short event alone cannot prove that the whole period complied.

The contract stores the accepted report, caller address, status counters, and report history. It does not store full webpage contents or transfer funds.

## Result statuses

- `BREACH` — confirmed covered service and qualifying incident; the conservative duration alone exceeds the SLA period's downtime allowance, or complete period data proves the limit was exceeded.
- `NO_BREACH` — complete period evidence confirms total downtime is within the allowance. One short incident is not enough for this result.
- `INSUFFICIENT_EVIDENCE` — scope, coverage, timing, exclusions, or full-period information is unknown or incomplete.
- `SOURCE_UNAVAILABLE` — a source fetch or extraction fails.

A transaction whose Explorer consensus result is `Undetermined` is **not** a stored witness, even if its GenVM execution returned a status string.

## Deployed StudioNet instance

- **Contract:** `0xA100f6e0BEBcda7A3E5C6887F6b8569DD4C9ec85`
- **Deployment transaction:** [0x0166f193…4b3c6](https://explorer-studio.genlayer.com/tx/0x0166f193ce632fa477afeeb9e137d96ce3d945747d42d387582d1fc114b4c3b6)

## Observed live test

One call was consensus-accepted and finalized:

| Service | Period | Status | Evidence |
|---|---|---|---|
| Git Operations | `2026-Q3` | `BREACH` | [StudioNet transaction](https://explorer-studio.genlayer.com/tx/0x396ab72d80241af2ebd917ac85f52cb92cf22a20f13a81193b8bf85cbd66015e) |

The call used GitHub's [Online Services SLA](https://github.com/customer-terms/github-online-services-sla) and [July 2026 availability report](https://github.blog/news-insights/company-news/github-availability-report-july-2026/). For the 92-day quarter, the 99.9% uptime target gives a 132.48-minute downtime allowance. The incident report states 424 minutes, while its start/end timestamps imply 426 minutes. The contract recorded the discrepancy and used the conservative 424-minute value; both durations exceed the allowance.

After the write, `get_state()` showed one witness and one breach. `get_last_report()` and `get_history_entry(0)` returned the stored report. See [`VERIFICATION.md`](VERIFICATION.md) for the full record, including the separate attempt that reached `Undetermined` and did not change contract state.

## Limitations and untested cases

- Only `BREACH` has been observed as a consensus-accepted, stored outcome.
- `NO_BREACH`, `INSUFFICIENT_EVIDENCE`, and `SOURCE_UNAVAILABLE` have not been observed as accepted, stored outcomes.
- The `GitHub Copilot` attempt returned `INSUFFICIENT_EVIDENCE` in GenVM but ended with Explorer consensus `Undetermined`; it is not counted as a successful witness.
- The current timestamp parser expects UTC values in `YYYY-MM-DDTHH:MM` format. Alternate formats, such as timestamps with seconds and a `Z` suffix, are not verified and can leave duration uncomputed.
- The contract relies on public source text and validator extraction. It does not inspect private customer monitoring, billing records, or the customer's governing agreement.
