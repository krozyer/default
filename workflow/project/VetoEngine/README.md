<div align="center">

# VetoEngine

### Minecraft Server Protection & Moderation Engine

**Intelligent Moderation · Automated Detection · Server Protection**

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.0.0-64748b?style=flat-square" alt="Version 1.0.0">
  <img src="https://img.shields.io/badge/Release-Initial-blue?style=flat-square" alt="Initial Release">
  <img src="https://img.shields.io/badge/Platform-Paper-green?style=flat-square" alt="Paper">
  <img src="https://img.shields.io/badge/Test%20Score-94%25-0891b2?style=flat-square" alt="Test Score 94%">
</p>

</div>

VetoEngine is a newly released Minecraft plugin designed to provide automated moderation, chat protection, and intelligent message detection.

This is the initial public release of the project.

---

## Overview

VetoEngine combines configurable moderation rules, wordlist-based detection, and an offline AI detection model to help server administrators manage chat moderation and monitor plugin activity.

## Features

| Feature | Description |
|---|---|
| AI Detection | Offline AI model for message analysis. |
| Smart Moderation | Automated message processing using configurable rules. |
| Wordlist Engine | Wordlist-based content detection. |
| Spam Protection | Configurable spam detection pipeline. |
| Player Reports | Player report generation and storage. |
| Self-Test Engine | Built-in functionality and stability checks. |

## Compatibility

| Component | Tested Version |
|---|---|
| Server Software | Paper |
| Minecraft | 1.21.8 |
| Java | 21 |
| Operating System | Linux amd64 |

> Other Minecraft versions and server software have not yet been confirmed by this test report.

## Installation

1. Download the VetoEngine `.jar` file from the repository's [Releases](https://github.com/krozyer/twozyer/releases) section.
2. Stop your Minecraft server.
3. Place the JAR file inside the `plugins` directory.
4. Start your server.
5. Check the console and plugin logs.

## Self-Test Results

The initial release completed its internal self-test with **105 successful checks out of 111**.

**Overall Score: 94%**

| Result | Count |
|---|:---:|
| Passed | 105 |
| Failed | 0 |
| Warnings | 0 |
| Skipped | 6 |
| Total | 111 |

### Why Were 6 Tests Skipped?

The skipped tests were caused by disabled features or unavailable test conditions:

1. Advertising filter was disabled.
2. No online players were available for online lookup.
3. No stored player records were available for offline lookup.
4. Discord integration was disabled.
5. Cloud AI integration was disabled.
6. Cross-server integration was disabled.

> **Note:** Skipped checks are not failed checks. These features were not fully tested in the current configuration.

## Performance & Stability

| Benchmark | Result |
|---|---|
| Rule-engine benchmark | 3,200 messages |
| Average processing time | 0.060 ms |
| Randomized input tests | 3,000 passed |
| Stability test | 45 seconds |
| Reported errors during soak test | 0 |
| Temporary storage test | 500,000 records |

The storage test measures temporary record creation, saving, and loading. It does not represent 500,000 simultaneous online players.

## Project Structure

```text
VetoEngine/
├── docs/
│   └── TEST-REPORT.md
├── reports/
│   ├── report.txt
│   └── latest.log
├── screenshots/
├── README.md
└── LICENSE
```

## Documentation

- [Detailed Test Report](docs/TEST-REPORT.md)
- [Release Reports](reports/)
- [Download Releases](https://github.com/krozyer/twozyer/releases)
- [Report a Bug](https://github.com/krozyer/twozyer/issues)

## Project Status

**Version 1.0.0 — Initial Public Release**

VetoEngine is a newly released project. Development, testing, and improvements are ongoing.

Features and compatibility may evolve in future releases.

Bug reports, feedback, and suggestions are welcome through [GitHub Issues](https://github.com/krozyer/twozyer/issues).

---

<div align="center">

**VETOENGINE**

Minecraft Server Protection & Moderation Engine

`v1.0.0` · `Initial Public Release` · `2026`

</div>
