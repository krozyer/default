VetoEngine

Minecraft Server Protection & Moderation Engine

VetoEngine is a newly released Minecraft plugin focused on server moderation, chat protection, automated detection, and player reporting.

This is the initial public release of the project. The goal is to provide server administrators with useful moderation tools, an offline AI detection system, and built-in testing capabilities.

Current Release

- Plugin: VetoEngine
- Version: 1.0.0
- Release: Initial Public Release
- Build: VE-1.0.0-KROZYER-2026
- Tested Server: Paper 1.21.8
- Java: 21

Features

- Automated moderation system
- Offline AI-powered message detection
- Wordlist-based detection
- Configurable spam protection pipeline
- Chat processing and filtering
- Player reporting system
- Data storage and retrieval
- Built-in engine self-test
- Performance and stability testing

Compatibility

The current release has been tested on:

Component| Version
Server Software| Paper
Minecraft| 1.21.8
Java| 21
Operating System| Linux amd64

Compatibility with other Minecraft versions and server software has not yet been established by this test report.

Installation

1. Download the VetoEngine plugin JAR from the repository's Releases section.
2. Stop your Minecraft server.
3. Place the JAR file inside the "plugins" folder.
4. Start your server.
5. Check the server console and plugin logs.

Internal Test Results

VetoEngine includes a built-in self-test system that checks different parts of the engine.

The initial release completed its self-test with the following results:

Result| Count
Passed| 105
Failed| 0
Warnings| 0
Skipped| 6
Total| 111

Overall Test Score: 94%

Why were 6 tests skipped?

The skipped tests were not failed tests. They were skipped because certain features were disabled or the required test conditions were unavailable.

- Advertising filter was disabled.
- Online player lookup had no online players to check.
- Offline player lookup had no stored player records.
- Discord integration was disabled.
- Cloud AI integration was disabled.
- Cross-server integration was disabled.

These results reflect the configuration and environment used during testing.

Performance and Stability

The internal report also recorded:

- 3,200 messages processed in the rule-engine benchmark.
- Average rule-engine processing time: 0.060 ms.
- 3,000 randomized input cases passed.
- 45-second stability test completed without reported errors.
- 500,000 temporary stored player records successfully created, saved, and loaded.

The 500,000-record test measures storage handling, not 500,000 simultaneous online players.

Documentation and Reports

Detailed documentation and testing records are available in this repository.

- "docs/TEST-REPORT.md" — Detailed self-test results.
- "reports/report.txt" — Original test report.
- "reports/latest.log" — Server log from the testing environment, if included.

Project Status

VetoEngine is a newly released project, and this is its first public release.

Development and testing are ongoing. Features and compatibility may change in future versions.

Feedback, bug reports, and suggestions are welcome through GitHub Issues.

---

VetoEngine
Minecraft Server Protection & Moderation Engine