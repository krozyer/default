<div align="center">

# VetoEngine — Test Report

![Result](https://img.shields.io/badge/self--test-PASS-brightgreen?style=for-the-badge)
![Score](https://img.shields.io/badge/score-94%25-blue?style=for-the-badge)
![Checks](https://img.shields.io/badge/checks-105%2F111-success?style=for-the-badge)
![Failed](https://img.shields.io/badge/failed-0-brightgreen?style=for-the-badge)

**Internal Self-Test · v1.0.0 · Build `VE-1.0.0-KROZYER-2026`**

*Fully local chat moderation, checked from the inside.*

</div>

---

## Short version

I ran VetoEngine's built-in self-test on a real Paper server. **105 of 111 checks passed, none failed.** The other 6 were skipped because the feature they cover was switched off or there was nothing to test yet (no players online, for example). Details are below, and you can run the same test yourself in a minute.

---

## Run the test yourself

You don't have to take my word for any of this. The self-test is built into the plugin, so you can run it on your own server whenever you like.

```
/veto test
```

- **Where to run it:** in-game, or straight from the **server console**. Both work.
- **How long it takes:** a short while. It runs a lot of checks, and the progress shows up in the chat or console message as it goes, so you can see it working.
- **Who can run it:** the same people who can use `/veto`, which means the `vetoengine.admin` permission (operators have it by default).

### Where the report is saved

Every run saves its own report on the server. Open your server files and go to:

```
plugins/
└── VetoEngine/
    └── test_report/
        └── (your latest test is in here)
```

Open the `test_report` folder and you'll find the most recent test inside. Your numbers may look different from mine, because speed depends on your hardware and your config.

---

## Summary

| Passed | Failed | Warnings | Skipped | Total |
|:------:|:------:|:--------:|:-------:|:-----:|
| **105** | **0** | **0** | **6** | **111** |

> Skipped checks did not fail. Either the optional feature was disabled or the test condition was not available.

## Test environment

| | |
|---|---|
| **Server** | Paper 1.21.8 |
| **Java** | 21.0.13.1 |
| **OS** | Linux amd64 |
| **Duration** | 55.9 s |

---

## Results by module

| Module | Result | What was checked |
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

Click a section to open it.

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

Spam protection was turned off in the active config, so the test used a temporary config instead.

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

Integrations that were turned off were not fully tested.

</details>

<details>
<summary><b>Performance benchmark</b></summary>

<br>

| Metric | Result |
|---|---|
| Messages processed | 3,200 |
| Average time | 0.060 ms |
| 99th percentile | < 0.306 ms |

</details>

<details>
<summary><b>Input & stability</b></summary>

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
<summary><b>Storage capacity (note)</b></summary>

<br>

The temporary storage test with 500,000 player records passed. Keep in mind that this only measures how well the storage handles that many records. It does **not** mean the plugin supports 500,000 players online at the same time.

</details>

---

## Skipped checks (6)

| # | Test | Why it was skipped |
|:-:|---|---|
| 1 | Advertising filter | Disabled, or invalid pattern in the config |
| 2 | Online player lookup | No players were online |
| 3 | Offline player lookup | No stored player records yet |
| 4 | Discord webhook | Integration disabled |
| 5 | Cloud AI | Disabled |
| 6 | Cross-server | Integration disabled |

If you turn these features on, `/veto test` will check them too.

---

## Final result

**SELF-TEST RESULT: PASS** — 105 passed · 0 failed · 0 warnings · 6 skipped · **94%**

The optional integrations and config-dependent features still need more testing. Results can also be different on other server setups and hardware, so it's worth running `/veto test` on your own server.

<div align="center"><sub>VetoEngine 1.0.0 · Internal Self-Test · Paper 1.21.8</sub></div>
