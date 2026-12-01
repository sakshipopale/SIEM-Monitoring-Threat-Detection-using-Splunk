# Windows Security Monitoring Dashboard

## 1. Overview

This dashboard was developed using **Splunk Enterprise** to monitor and analyze Windows Security Event Logs collected from a Windows 11 endpoint.

The primary objective is to provide a centralized view of login activity, identify failed authentication attempts, analyze successful logon patterns, and detect repeated failed login attempts using SPL (Search Processing Language).

The dashboard contains five panels that help visualize authentication activity and support basic security event investigation.

## 2. Tools and Technologies

- **SIEM Platform:** Splunk Enterprise
- **Operating System:** Windows 11
- **Log Source:** Windows Security Event Logs
- **Query Language:** Splunk Processing Language (SPL)
- **Events Analyzed:** Event ID 4624 and Event ID 4625

## 3. Dashboard Panels

### Panel 1: Login Activity Overview

**Purpose:** Provides a summary of successful and failed login events collected from Windows Security Logs.

**Key Findings:**
- Successful login events: 1,102
- Failed login events: 2

**Security Relevance:** Provides a quick overview of authentication activity and helps identify the balance between successful and unsuccessful login events.

### Panel 2: Failed Login Trend

**Purpose:** Displays failed login events over time to identify unusual patterns or increases in authentication failures.

**Key Findings:**
- November 23, 2026: 1 failed login event
- December 1, 2026: 1 failed login event

**Security Relevance:** Monitoring failed login trends can help identify suspicious authentication activity. In this dataset, the two events occurred on separate dates and did not indicate a concentrated sequence of failures.

### Panel 3: Successful Logins by Logon Type

**Purpose:** Categorizes successful authentication events based on Windows Logon Type.

**Observed Results:**

| Logon Type | Description | Event Count |
|---|---|---:|
| 5 | Service Logon | 918 |
| 11 | Cached Interactive Logon | 88 |
| 7 | Workstation Unlock | 72 |
| 2 | Interactive Logon | 24 |

**Security Relevance:** Understanding logon types helps distinguish between interactive user activity, service authentication, workstation unlocks, and cached logons.

*Note: These values represent event counts, not unique users or individual login sessions.*

### Panel 4: Failed Login Event Details

**Purpose:** Displays detailed information about failed authentication events (Windows Event ID 4625).

**Fields Monitored:**
- Timestamp
- Host
- Event ID
- Failed Account
- Logon Type
- Source IP Address

**Key Findings:**
- Two failed authentication events were observed.
- Both events were associated with the local Windows endpoint.
- The observed source address was 127.0.0.1 (localhost).
- The extracted account value was SAKSHI-PC$.

**Security Relevance:** Examining individual event details helps investigate authentication failures and understand their context.

### Panel 5: Repeated Failed Login Detection

**Purpose:** Identifies hosts with two or more failed login attempts within a five-minute time window.

**Detection Logic:**
- Monitors Windows Event ID 4625.
- Groups failed login events into five-minute intervals.
- Counts failed attempts by timestamp and host.
- Flags groups containing two or more failed attempts.

**Observed Result:** No matching results were found in the collected dataset.

**Security Relevance:** This basic threshold-based detection can help identify concentrated failed login activity that may warrant further investigation.

*Note: This is a search-based detection query, not an automatically scheduled Splunk alert. The absence of matching results does not prove that the endpoint is free from attacks.*

## 4. Key Observations

1. A total of 1,102 successful and 2 failed authentication events were observed.
2. Service logons (Type 5) accounted for the highest number of successful authentication events.
3. Both failed authentication events originated from the local endpoint, with 127.0.0.1 recorded as the source address.
4. The two failed events occurred on separate dates.
5. No host met the configured threshold of two or more failed attempts within five minutes.

## 5. Conclusion

The Windows Security Monitoring Dashboard demonstrates how Splunk Enterprise can be used to collect, search, analyze, and visualize Windows authentication events.

By monitoring successful logons, failed logons, logon types, and repeated authentication failures, the dashboard provides a basic foundation for SIEM monitoring and security event investigation.

This project helped develop practical skills in Windows Event Log analysis, SPL query writing, dashboard creation, and interpreting authentication-related security events.

## 6. Project Scope

This dashboard is a beginner-level endpoint monitoring lab built using locally collected Windows Security Logs. Its findings are limited to the available event data and configured detection logic. It does not represent enterprise-wide monitoring or confirm the presence or absence of malicious activity.
