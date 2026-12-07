# Verification — Donut Manager 3.5

Base: the exact uploaded Donut_Manager_3.4_Final.zip, extracted and inspected.

## Executed locally

- `node --test` using Node 22.16.0: **78 tests passed, 0 failed**, including all 70 existing tests and 8 new reliability tests. One prior stale-kick fixture was adjusted to send the stale kick after the next session starts; a kick during the current retry wait now cancels that retry.
- `python tests/vpn-admin-python.py`: broker checks passed.
- `node --check` for all JavaScript under src, public, scripts and tests: passed.
- `bash -n` for every shell script: passed.
- ZIP integrity check: passed (performed after writing this report).

## New regression coverage

1. Nested DNS/transport errors are recognized; explicit access denials, TLS and unknown errors are terminal.
2. Java reset followed by a nested DNS error during a retry retains the bounded budget.
3. Bedrock checksum failure retires that session; a simulated late native callback after listener removal does not crash the worker or disconnect a healthy Java session.
4. Active-client errors are not swallowed.
5. A worker restart resumes a recorded eligible transient retry, not an arbitrary or previously healthy session.
6. Kicks, including a late Java kick during a retry wait, manual stop and authentication rejection cancel recovery records.
7. Changed endpoint or disabled auto-reconnect invalidates recorded recovery.
8. The retry cap and existing VPN route guard are enforced on restored retries.

## Preserved and limitations

The existing Bedrock 3.61.0 dependency pin, native RakNet build checks, namespace proof, VPN firewall and approved endpoint rules, 23–30 second post-spawn command delay, and worker HTTPS checks are retained. No encryption/checksum verification is disabled. This is targeted session recovery, not complete per-bot process isolation. A native crash, unknown error, unavailable tunnel or explicit rejection may still require manual action. An unexpected worker exit only restores known pending transient retries; deliberate service restarts and unknown failures do not automatically start accounts. The root systemd deployment, dependency installation, actual library callback sequence, live Minecraft login, full upgrade and overnight soak test could not be performed here. Network access to the npm registry was unavailable in the build environment. Simulated clients are not proof that the real upstream checksum issue is eliminated. This release must not be described as bug-free.
