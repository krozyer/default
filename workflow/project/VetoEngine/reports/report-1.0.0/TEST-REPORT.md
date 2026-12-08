<div align="center">

# VetoEngine — Test Report

![Result](https://img.shields.io/badge/self--test-PASS-brightgreen?style=for-the-badge)
![Score](https://img.shields.io/badge/score-94%25-blue?style=for-the-badge)
![Checks](https://img.shields.io/badge/checks-105%2F111-success?style=for-the-badge)
![Failed](https://img.shields.io/badge/failed-0-brightgreen?style=for-the-badge)

**Internal Self-Test · v1.0.0 · Build `VE-1.0.0-KROZYER-2026`**

</div>

---

## Summary

| Passed | Failed | Warnings | Skipped | Total |
|:------:|:------:|:--------:|:-------:|:-----:|
| **105** | **0** | **0** | **6** | **111** |

> Skipped checks did not fail. Either the optional feature was disabled or the test condition was not available.

## Environment

| | |
|---|---|
| **Server** | Paper 1.21.8 |
| **Java** | 21.0.13.1 |
| **OS** | Linux amd64 |
| **Duration** | 55.9 s |

---

## Results by Module

| Module | Result | Details |
|---|:---:|---|
| Detection Engine | PASS | 17/17 probes, 20/20 AI scoring tests |
| Moderation & Chat | PASS | Fake-player tests, spam guard (temp config), chat module |
| Storage & Logging | PASS | Storage, report save/readback, logging |
| Commands & Permissions | PASS | All checks passed |
| Player Reporting | PASS | Writer save/readback OK (2 lookups skipped) |
| Storage Capacity | PASS | 500,000 temp records create/save/load |
| Performance | PASS | 0.060 ms avg per message |
| Input & Stability | PASS | 3,000 hostile inputs, 45 s soak, 0 errors |

---

## Details

<details>
<summary><b>Detection Engine</b></summary>

<br>

| Component | Value |
|---|---|
| Wordlist files | 251 (728 KB) |
| Total terms | 50,096 |
| Detection probes | 17/17 passed |
| Offline AI model | `model.quant.onnx` (27 MB), loaded |
| Vocabulary | `vocab.txt` (226 KB) |
| Avg AI inference | 4.3 ms |
| AI scoring tests | 20/20 passed |

</details>

<details>
<summary><b>Moderation & Chat</b></summary>

<br>

| Component | Result |
|---|:---:|
| Moderation pipeline | PASS |
| Fake player tests | PASS |
| Spam guard pipeline | PASS |
| Chat module | PASS |
| Advertising filter | SKIPPED |

Spam protection was disabled in the active config, so it was tested with a temporary config.

</details>

<details>
<summary><b>Network & Integrations</b></summary>

<br>

| Component | Status |
|---|:---:|
| Network module | Running |
| Update checker | Enabled |
| Discord integration | Disabled |
| Cloud AI | Disabled |
| Cross-server | Disabled |

Disabled integrations were not fully tested.

</details>

<details>
<summary><b>Performance Benchmark</b></summary>

<br>

| Metric | Result |
|---|---|
| Messages processed | 3,200 |
| Average time | 0.060 ms |
| 99th percentile | < 0.306 ms |

</details>

<details>
<summary><b>Input & Stability</b></summary>

<br>

| Test | Result |
|---|---|
| Randomized input cases | 3,000 (PASS) |
| TPS during test | 20.02 |
| Avg tick time | 0.6 ms |
| Soak test | 45 s (PASS) |
| Rule calls | 59,910 |
| Pipeline messages | 76 |
| Reported errors | **0** |

</details>

<details>
<summary><b>Storage Capacity (note)</b></summary>

<br>

The temporary storage test with 500,000 player records passed. This only measures storage handling; it does **not** show support for 500,000 simultaneous online players.

</details>

---

## Skipped Checks (6)

| # | Test | Reason |
|:-:|---|---|
| 1 | Advertising filter | Disabled / invalid pattern config |
| 2 | Online player lookup | No players online |
| 3 | Offline player lookup | No stored player records |
| 4 | Discord webhook | Integration disabled |
| 5 | Cloud AI | Disabled |
| 6 | Cross-server | Integration disabled |

---

## Final Result

**SELF-TEST RESULT: PASS** — 105 passed · 0 failed · 0 warnings · 6 skipped · **94%**

Further testing of optional integrations and config-dependent features is still pending. Results may differ on other server configurations and hardware.

<div align="center"><sub>VetoEngine 1.0.0 · Internal Self-Test · Paper 1.21.8</sub></div>
