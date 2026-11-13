# Integration Testing

## Purpose
Verify the client, proposed API, storage, and optional notification delivery work together under realistic failures.

## Core scenarios
1. Register/sign in, create property and meter, record reading and recharge, then inspect history.
2. Read analytics with enough, insufficient, stale, and contradictory records.
3. Correct a reading and verify derived data is refreshed or invalidated.
4. Attempt cross-account access and confirm denial.
5. Simulate timeout/retry and ensure no duplicate record is created.
6. Disable notifications or revoke platform permission and confirm delivery is suppressed.
7. Exercise API and UI in Arabic RTL and English LTR.

Use isolated test environments and synthetic accounts. External providers are not assumed; mock adapters and test failure handling if introduced. Related: [API overview](../08-api/api-overview.md).
