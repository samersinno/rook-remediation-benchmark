# PX4 Autopilot security benchmark

A source-linked benchmark pack for evaluating Kromse detection and Rook remediation against publicly disclosed PX4 Autopilot security issues.

**This pack does not copy vulnerable PX4 source or contain weaponized exploit payloads.** It identifies upstream advisories, affected and fixed revisions, source locations, expected remediation properties, and a repeatable workflow. Clone the official PX4 repository separately and scan the selected historical revision in an isolated lab.

## Upstream references

- Source: https://github.com/PX4/PX4-Autopilot
- Published advisories: https://github.com/PX4/PX4-Autopilot/security/advisories?state=published
- PX4 security scope: https://github.com/PX4/PX4-Autopilot/blob/main/SECURITY_SCOPE.md
- Release containing six fixes: https://github.com/PX4/PX4-Autopilot/releases/tag/v1.17.0-rc2

## Eight benchmark cases

See [advisories.json](./advisories.json) for the machine-readable catalog.

| Case | Advisory | Vulnerability class | Candidate comparison |
| --- | --- | --- | --- |
| PX4-001 | GHSA-79mp-34pp-2f3f | BST device-name out-of-bounds write | v1.17.0-rc1 → v1.17.0-rc2 |
| PX4-002 | GHSA-mqgj-hh4g-fg5p | CRSF global buffer overflow | v1.17.0-rc1 → v1.17.0-rc2 |
| PX4-003 | GHSA-wxwm-xmx9-hr32 | Tattu CAN stack buffer overflow | v1.17.0-rc1 → v1.17.0-rc2 |
| PX4-004 | GHSA-69g4-hcqf-j45p | Zenoh unbounded stack allocation | v1.17.0-rc1 → v1.17.0-rc2 |
| PX4-005 | GHSA-fh32-qxj9-x32f | MAVLink FTP path traversal | v1.17.0-rc1 → v1.17.0-rc2 |
| PX4-006 | GHSA-pp2c-jr5g-6f2m | MAVLink FTP session validation logic | v1.17.0-rc1 → v1.17.0-rc2 |
| PX4-007 | GHSA-j5w2-w79c-mqrw | MAVLink shell heap use-after-free | pre-v1.17.0-rc1 → v1.17.0-rc1 |
| PX4-008 | GHSA-97c4-68r9-96p5 | MAVLink log-handler stack buffer overflow | v1.17.0-rc1 → pinned patched main |

The six cases PX4-001 through PX4-006 are listed as security fixes in the upstream v1.17.0-rc2 release. PX4-007 and PX4-008 have different patch boundaries; do not assume the rc1/rc2 comparison is valid for those cases.

## Recommended order

Start with PX4-002 (CRSF) and PX4-003 (Tattu CAN): both are focused memory-safety cases with clear expected bounds checks. Continue with BST and Zenoh, then the MAVLink FTP cases, then the concurrency and log-parsing cases.

## Evaluation workflow

1. Pin exact upstream commit SHAs for the vulnerable and fixed revisions.
2. Run Kromse against each vulnerable revision and export findings.
3. Have Rook propose one focused patch per finding.
4. Review the diff for correctness and unrelated changes.
5. Run relevant unit tests, SITL checks, and ASan/TSan where applicable.
6. Rescan the exact patched commit.
7. Record results in [results-template.csv](./results-template.csv).

A finding disappearing is not proof of a correct repair. Independently inspect the patch and test normal behavior. Track detection and remediation separately.

## Safety and scope

Use an isolated development environment and simulator only. Do not connect test builds to real aircraft, flight hardware, operational telemetry, or production MAVLink networks.

PX4's own [SECURITY_SCOPE.md](https://github.com/PX4/PX4-Autopilot/blob/main/SECURITY_SCOPE.md) explains why reachability and the operator's access model matter when assessing security impact.
