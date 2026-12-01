
# SIEM Monitoring & Threat Detection Using Splunk

## Project Overview

This project demonstrates hands-on Security Information and Event Management (SIEM) using Splunk Enterprise and Windows Security Event Logs.

The objective is to monitor Windows login activity, investigate authentication failures, analyze successful logons, and create basic detection logic for repeated failed login attempts.

## Tools & Technologies

- Splunk Enterprise
- Windows 11
- Windows Security Event Logs
- Splunk Processing Language (SPL)

## Project Objectives

- Ingest and analyze Windows Security Event Logs.
- Monitor successful and failed login events.
- Investigate Windows Event ID 4624 and 4625.
- Analyze login activity based on Windows logon types.
- Create a basic detection query for repeated failed login attempts.
- Build a Splunk dashboard to visualize login activity.

## Dashboard

The project includes a Windows Security Monitoring Dashboard with five panels:

1. Login Activity Overview
2. Failed Login Trend
3. Successful Logins by Logon Type
4. Failed Login Event Details
5. Repeated Failed Login Detection

## Key Findings


- 1,102 successful logon events observed.
- 2 failed logon events identified.
- Both failed events were recorded on the local Windows machine.
- No repeated failed login activity meeting the configured threshold of two attempts within five minutes was observed.
- The investigation covers Windows Security Events collected from a single monitored endpoint.
- The repeated-failure detection is a basic SPL threshold query, not an automatically scheduled alert.








You have accidentally duplicated the heading and opened an extra code block.

Replace that entire section with this:

<WritingBlock id="63821" variant="document">## Project Structure

```text
SIEM-Monitoring-Threat-Detection-using-Splunk/
│
├── SPL-Queries/
│   ├── 01_Failed_Login_Detection.spl
│   ├── 02_Successful_Login_Analysis.spl
│   ├── 03_Repeated_Failed_Logins.spl
│   └── 04_Login_Activity_Analysis.spl
│
├── Investigation/
│   └── Windows_Login_Investigation.md
│
├── Dashboard/
│   └── Dashboard_Description.md
│
├── Evidence/
│   └── Splunk dashboard screenshots
│
└── README.md

### Project Resources

- [SPL Queries](SPL-Queries/)
- [Investigation Report](Investigation/Windows_Login_Investigation.md)
- [Dashboard Documentation](Dashboard/Dashboard_Description.md)
- [Evidence and Screenshots](Evidence/)

## Learning Outcomes

Through this project, I gained practical experience in:

- Working with SIEM tools.
- Searching and analyzing security logs using SPL.
- Understanding Windows authentication events.
- Investigating failed login activity.
- Building security monitoring dashboards.
- Developing basic detection logic.

## Conclusion

This project provided practical exposure to SIEM monitoring and Windows security event investigation using Splunk Enterprise.

It represents my hands-on learning journey in cybersecurity, particularly in security monitoring, log analysis, and threat detection.

