VetoEngine

<div align="center">VETOENGINE

MINECRAFT SERVER PROTECTION ENGINE

Intelligent Moderation. Automated Detection. Server Protection.

A new-generation Minecraft moderation plugin built to help server administrators monitor, analyze, and protect their communities.

<br/>""Version" (https://img.shields.io/badge/VERSION-1.0.0-64748b?style=for-the-badge)" (https://github.com/)
""Release" (https://img.shields.io/badge/RELEASE-INITIAL-2563eb?style=for-the-badge)" (https://github.com/)
""Platform" (https://img.shields.io/badge/PLATFORM-PAPER-16a34a?style=for-the-badge)" (https://papermc.io/)
""Test Score" (https://img.shields.io/badge/SELF--TEST-94%25-0891b2?style=for-the-badge)" (docs/TEST-REPORT.md)

"Features" (#-features) · "Installation" (#-installation) · "Test Results" (#-test-results) · "Documentation" (#-documentation)

</div>---

01 — Introduction

VetoEngine is a newly released Minecraft server plugin focused on automated moderation, chat protection, and intelligent message detection.

The engine combines configurable rule-based systems, extensive wordlists, and an offline AI detection model to provide server administrators with moderation tools.

This repository represents the first public release — v1.0.0.

02 — Features

<table>
<tr>
<td width="50%">AI Detection

Locally loaded offline AI model for message analysis without requiring Cloud AI.

</td>
<td width="50%">Smart Moderation

Automated message processing through configurable moderation rules.

</td>
</tr>
<tr>
<td width="50%">Wordlist Engine

Large wordlist collection for identifying potentially inappropriate content.

</td>
<td width="50%">Spam Protection

Configurable spam detection and message-processing pipeline.

</td>
</tr>
<tr>
<td width="50%">Player Reports

Player report generation, storage, and retrieval.

</td>
<td width="50%">Self-Test Engine

Built-in testing system for checking plugin functionality and stability.

</td>
</tr>
</table>03 — System Compatibility

Environment| Tested Configuration
Server Software| Paper
Minecraft Version| 1.21.8
Java Runtime| Java 21
Operating System| Linux amd64

«Compatibility with additional versions and server software has not yet been established by this release's test report.»

04 — Installation

Step 1 — Download

Download the VetoEngine ".jar" file from the repository's Releases section.

Step 2 — Install

Place the plugin JAR inside your Minecraft server's "plugins" directory.

Step 3 — Start

Start or restart your Minecraft server.

Step 4 — Verify

Check the server console and plugin logs to confirm successful initialization.

05 — Test Results

The initial release completed its internal self-test with 105 successful checks out of 111.

<div align="center">94%

INITIAL SELF-TEST SCORE

"Passed" (https://img.shields.io/badge/PASSED-105-success?style=for-the-badge)
"Failed" (https://img.shields.io/badge/FAILED-0-success?style=for-the-badge)
"Warnings" (https://img.shields.io/badge/WARNINGS-0-blue?style=for-the-badge)
"Skipped" (https://img.shields.io/badge/SKIPPED-6-yellow?style=for-the-badge)

</div>Test Breakdown

Test Category| Result
Passed| 105
Failed| 0
Warnings| 0
Skipped| 6
Total Checks| 111

Understanding the Skipped Tests

The six skipped checks were caused by disabled features or unavailable test conditions:

1. Advertising filter was disabled.
2. No online players were available for online lookup.
3. No stored player records were available for offline lookup.
4. Discord integration was disabled.
5. Cloud AI integration was disabled.
6. Cross-server integration was disabled.

Important: Skipped checks are not failed checks. These features were not fully tested in the current configuration.

06 — Performance & Stability

The internal test report recorded the following results:

Benchmark| Result
Rule-engine benchmark| 3,200 messages
Average processing time| 0.060 ms
Randomized input tests| 3,000 passed
Stability test| 45 seconds
Reported errors during soak test| 0
Temporary storage test| 500,000 records

The storage test verifies temporary record creation, saving, and loading. It does not represent 500,000 simultaneous online players.

07 — Project Structure

VetoEngine/
│
├── docs/
│   └── TEST-REPORT.md
│
├── reports/
│   ├── report.txt
│   └── latest.log
│
├── screenshots/
│
├── README.md
└── LICENSE

08 — Documentation

Resource| Description
"Detailed Test Report" (docs/TEST-REPORT.md)| Complete self-test results
"Release Reports" (reports/)| Original reports and logs
"GitHub Releases" (../../releases)| Available release downloads
"GitHub Issues" (../../issues)| Bug reports and feedback

09 — Release Information

<div align="center">VetoEngine v1.0.0

<kbd>INITIAL PUBLIC RELEASE</kbd>

This is the first public release of VetoEngine.

Development, testing, and improvements are ongoing. Features and compatibility may evolve in future releases.

Feedback, bug reports, and suggestions are welcome through GitHub Issues.

<br/>---

VETOENGINE

BUILT FOR MINECRAFT SERVER PROTECTION

<sub>Version 1.0.0 · Initial Public Release · 2026</sub>

</div>