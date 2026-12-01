
# Windows Login Activity Investigation

## 1. Project Overview

This investigation analyzes Windows Security Event Logs using Splunk Enterprise to monitor successful and failed login activity.

**Tools used:**
- Splunk Enterprise
- Windows 11 Security Event Logs
- Splunk Processing Language (SPL)

## 2. Investigation Objectives

- Monitor successful and failed login events.
- Identify failed authentication attempts.
- Analyze login activity by logon type.
- Check for repeated failed login attempts within a five-minute window.

## 3. Events Investigated

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |

## 4. Successful Login Analysis

A total of 1,102 successful logon events were observed in the available search results.

| Logon Type | Event Count |
|---|---:|
| Type 5 – Service | 918 |
| Type 11 – Cached Interactive | 88 |
| Type 7 – Unlock | 72 |
| Type 2 – Interactive | 24 |
| **Total** | **1,102** |

These figures represent recorded events, not unique users or individual login sessions.

## 5. Failed Login Investigation

Two failed logon events (Event ID 4625) were identified.

| Date and Time | Host | Account | Logon Type | Source Address |
|---|---|---|---|---|
| 23 Nov 2026, 15:55:04 | sakshi-pc | SAKSHI-PC$ | 2 | 127.0.0.1 |
| 1 Dec 2026, 13:12:44 | sakshi-pc | SAKSHI-PC$ | 2 | 127.0.0.1 |

Additional observed event details:
- Status: 0xC000006D
- SubStatus: 0xC0000380
- Logon Process: User32
- Authentication Package: Negotiate

The account name shown is the computer's machine account. The source address is the local loopback address (127.0.0.1).

These observations indicate local authentication failures. The available evidence does not establish an external attack.

## 6. Repeated Failed Login Detection

A Splunk search was created to identify two or more failed login events occurring on the same host within a five-minute interval.

**Detection threshold:** 2 or more failed attempts within 5 minutes.

The search returned no matching results.

The two observed failed login events occurred on different dates, so they did not meet the configured threshold.

This does not indicate a query failure; it means no matching activity was found in the available data.

## 7. Investigation Findings

- Successful logon events were present in the collected Windows Security logs.
- Two failed logon events were identified.
- Both failed events were associated with the same host and local source address.
- No repeated failed login pattern meeting the configured five-minute threshold was observed.

## 8. Conclusion

This investigation demonstrates how Splunk Enterprise can be used to collect, search, analyze, and visualize Windows Security Event Logs.

SPL queries were used to examine successful logons, investigate failed authentication events, and check for repeated failures.

The findings are limited to the Windows Security events available on the monitored endpoint during the investigation period. Further monitoring and additional log sources would be needed for broader threat detection.
