
# Windows Security Monitoring Dashboard

## Overview

A Splunk Classic Dashboard created to monitor Windows Security Event Logs and visualize login activity on a Windows endpoint.

## Dashboard Panels

### 1. Login Activity Overview
Displays the total number of successful and failed login events.

Observed results:
- Successful login events: 1,102
- Failed login events: 2

### 2. Failed Login Trend
A time-series visualization showing failed login events over time.

Observed results:
- 23 November 2026: 1 failed event
- 1 December 2026: 1 failed event

### 3. Successful Logins by Logon Type
A pie chart showing the distribution of successful logon events by Windows logon type.

Observed results:
- Type 5: 918
- Type 11: 88
- Type 7: 72
- Type 2: 24

### 4. Failed Login Event Details
A table displaying:
- Event timestamp
- Host
- Event ID
- Failed account
- Logon type
- Source IP address

### 5. Repeated Failed Login Detection
Checks for two or more failed login events within a five-minute interval on the same host.

No matching events were found in the available dataset.

## Purpose

The dashboard provides a centralized view of Windows login activity and helps investigate authentication failures using Splunk.
