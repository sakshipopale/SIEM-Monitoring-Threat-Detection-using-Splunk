# Windows Security Monitoring Dashboard

## Overview

A Splunk Classic Dashboard created to monitor Windows Security Event Logs and visualize login activity on a Windows endpoint.

## Dashboard Panels

1. **Login Activity Overview**
   - 1,102 successful login events
   - 2 failed login events

2. **Failed Login Trend**
   - 23 November 2026: 1 failed event
   - 1 December 2026: 1 failed event

3. **Successful Logins by Logon Type**
   - Type 5: 918
   - Type 11: 88
   - Type 7: 72
   - Type 2: 24

4. **Failed Login Event Details**
   - Timestamp
   - Host
   - Event ID
   - Failed account
   - Logon type
   - Source IP address

5. **Repeated Failed Login Detection**
   -This detection uses a basic five-minute threshold and is intended for lab analysis. It is not configured as a scheduled alert.
   - Checks for two or more failed events within five minutes on the same host.
   - No matching events were found in the available dataset.

## Purpose

The dashboard provides a centralized view of Windows login activity and supports investigation of authentication failures using Splunk.
