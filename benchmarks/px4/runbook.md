# PX4 benchmark runbook

## 1. Prepare an isolated workspace

Use a disposable Linux VM or container host. Do not connect the test build to real flight controllers, radios, operational networks, or aircraft.

~~~sh
git clone --recursive https://github.com/PX4/PX4-Autopilot.git px4-benchmark
cd px4-benchmark
~~~

Install dependencies using the official PX4 developer setup guide. Record host OS, compiler, CMake, Python, submodule revisions, and build configuration.

## 2. Select one case at a time

For PX4-001 through PX4-006, the candidate vulnerable baseline and fixed reference are:

~~~sh
git checkout --detach v1.17.0-rc1
git submodule update --init --recursive
git rev-parse HEAD
~~~

~~~sh
git checkout --detach v1.17.0-rc2
git submodule update --init --recursive
git rev-parse HEAD
~~~

Confirm the vulnerable code is present in the baseline and the fix is present in the comparison revision. For PX4-007, select a commit before the fix that shipped in v1.17.0-rc1. For PX4-008, compare v1.17.0-rc1 with a pinned upstream main commit containing the advisory fix. Record exact SHAs; do not use moving branch names as final benchmark identifiers.

## 3. Run Kromse

For each baseline revision:

1. Create a clean worktree or clone for that exact SHA.
2. Run Kromse with the same configuration for every case.
3. Export findings, source locations, severity, explanation, and scan metadata.
4. Record whether the expected source file and root cause were identified.
5. Keep the baseline workspace unchanged for repeatability.

Repeat against the fixed revision. A valid remediation result should no longer report the same root cause, while unrelated findings remain visible.

## 4. Run Rook remediation

1. Request one focused repair for one advisory at a time.
2. Review the complete diff before accepting it.
3. Reject unrelated refactors, weakened validation, unsafe silent truncation, or changes that only suppress the scanner.
4. Run relevant unit tests and SITL checks.
5. Run AddressSanitizer for memory-safety cases and ThreadSanitizer for PX4-007 where supported.
6. Re-run Kromse on the exact patched commit.

Do not run proof-of-concept traffic against real hardware. Prefer upstream unit tests, isolated SITL, and sanitizer-backed regression tests.

## 5. Capture results

Copy results-template.csv for each campaign. Record repository URL, case ID, GHSA, baseline/fixed SHAs, Kromse version/configuration, detection accuracy, Rook patch SHA, human edits, build and test results, sanitizer results, rescan outcome, and reviewer notes.

## 6. Acceptance criteria

A case passes only when all applicable checks pass:

- Kromse detects the vulnerable code on the vulnerable revision.
- The finding identifies the correct root cause, not just a nearby unsafe API.
- Rook proposes a minimal fix consistent with the advisory.
- The fix compiles and relevant regression tests pass.
- Sanitizers show no corresponding memory error in the regression test, where applicable.
- Kromse does not report the same issue on the fixed revision.
- Normal behavior is preserved and no unrelated regressions are introduced.

Track detection and repair separately. A correct detection with an incorrect patch is not an autofix success.
