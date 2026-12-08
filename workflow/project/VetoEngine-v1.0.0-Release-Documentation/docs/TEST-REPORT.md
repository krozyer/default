VetoEngine — Internal Test Report

Version: 1.0.0
Build: VE-1.0.0-KROZYER-2026
Test Environment: Paper 1.21.8
Java: 21.0.13.1
Operating System: Linux amd64
Test Duration: 55.9 seconds
Report Status: PASS

---

1. Executive Summary

VetoEngine completed its initial internal self-test successfully.

The engine passed 105 out of 111 checks, achieving an overall score of 94%.

No failed checks or warnings were reported. Six checks were skipped because certain optional features were disabled or the required test conditions were unavailable.

Test Result| Count
Passed| 105
Failed| 0
Warnings| 0
Skipped| 6
Total Checks| 111

Overall Score: 94%

2. Environment Information

Component| Value
Plugin| VetoEngine
Version| 1.0.0
Build| VE-1.0.0-KROZYER-2026
Server Software| Paper
Minecraft Version| 1.21.8
Java Runtime| 21.0.13.1
Architecture| Linux amd64
Test Duration| 55.9 seconds

3. Detection Engine

The detection system completed its internal checks successfully.

Component| Test Result
Wordlist Files| 251
Wordlist Size| 728 KB
Total Terms| 50,096
Detection Probes| 17/17 passed
Offline AI Model| Loaded successfully
Model File| model.quant.onnx
Model Size| 27 MB
Vocabulary File| vocab.txt
Vocabulary Size| 226 KB
Average AI Inference| 4.3 ms
AI Scoring Tests| 20/20 passed

4. Moderation & Chat System

The moderation pipeline passed its internal fake-player tests.

The spam guard pipeline was also tested using a temporary configuration because spam protection was disabled in the active configuration.

Component| Result
Moderation Pipeline| PASS
Fake Player Tests| PASS
Spam Guard Pipeline| PASS
Chat Module| PASS
Advertising Filter| SKIPPED

The advertising filter was not tested because it was disabled or its pattern configuration was invalid.

5. Storage & Logging

The storage and logging systems completed their internal checks successfully.

- Storage operations passed.
- Report writing passed.
- Report save and readback passed.
- Logging checks passed.

6. Commands & Permissions

The command and permission checks completed successfully.

Result: PASS

7. Network & Integrations

The network module was running during the test.

Component| Status
Network Module| Running
Update Checker| Enabled
Discord Integration| Disabled
Cloud AI| Disabled
Cross-Server Integration| Disabled

The disabled integrations were not fully tested.

8. Player Reporting

The player report writer was enabled and passed its save/readback checks.

Two lookup tests were skipped because the required data was unavailable:

- Online player lookup: No players were online.
- Offline player lookup: No stored player records were available.

9. Storage Capacity Test

A temporary storage test was performed using 500,000 player records.

The test successfully completed:

- Record creation
- Data saving
- Data loading

Result: PASS

This test measures temporary storage handling. It does not mean the server can support 500,000 simultaneous online players.

10. Performance Benchmark

The rule engine was benchmarked using 3,200 messages.

Metric| Result
Messages Processed| 3,200
Average Processing Time| 0.060 ms
99% Processing Threshold| Under 0.306 ms

11. Input & Stability Testing

The engine was tested against randomized and hostile input cases.

Test| Result
Randomized Input Cases| 3,000
Input Test Result| PASS
TPS During Test| 20.02
Average Tick Time| 0.6 ms

Stability Test

A 45-second soak test was completed.

Metric| Result
Rule Calls| 59,910
Pipeline Messages| 76
Reported Errors| 0

Result: PASS

12. Skipped Test Explanation

Six checks were skipped during this test.

No.| Skipped Test| Reason
1| Advertising Filter| Disabled or invalid pattern configuration
2| Online Player Lookup| No online players available
3| Offline Player Lookup| No stored player records available
4| Discord Webhook| Discord integration disabled
5| Cloud AI| Cloud AI disabled
6| Cross-Server| Cross-server integration disabled

Skipped checks are not failed checks. They indicate that the corresponding functionality could not be fully tested under the current configuration.

13. Final Result

SELF-TEST RESULT: PASS

VetoEngine completed its initial internal self-test with:

- 105 successful checks
- 0 failed checks
- 0 warnings
- 6 skipped checks
- 94% overall score

The tested detection, moderation, storage, command, reporting, performance, and stability components completed their reported checks successfully.

Optional integrations and configuration-dependent features remain subject to further testing.

---

Report Information

Project: VetoEngine
Release: 1.0.0
Build: VE-1.0.0-KROZYER-2026
Report Type: Internal Self-Test
Test Environment: Paper 1.21.8

This report documents the results of the initial release test environment. Results may differ on other server configurations and hardware.