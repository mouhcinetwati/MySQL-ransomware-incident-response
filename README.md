# MySQL-ransomware-incident-response
A hands-on cybersecurity incident response investigation analyzing MySQL audit logs and Microsoft Defender telemetry to reconstruct a ransomware attack, identify IOCs, build an attack timeline, and develop KQL threat-hunting queries and remediation recommendations.
# MySQL Ransomware Incident Response Investigation

## Overview

This project documents a hands-on Security Operations Center (SOC) investigation into a suspected MySQL ransomware incident.

Using Microsoft Defender Advanced Hunting telemetry and MySQL audit logs, the investigation examines suspicious authentication activity, potentially unauthorized database operations, ransomware indicators, and evidence of attempted anti-forensic activity.

The objective is to reconstruct the incident timeline, assess the potential impact, identify Indicators of Compromise (IOCs), and document actionable incident response recommendations.

## Investigation Objectives

- Analyze endpoint telemetry using Microsoft Defender Advanced Hunting.
- Investigate suspicious MySQL authentication attempts and database queries.
- Identify destructive database operations, including `DROP DATABASE`.
- Investigate ransom-note creation and database manipulation.
- Extract and document Indicators of Compromise (IOCs).
- Reconstruct the attack timeline using timestamped evidence.
- Develop KQL queries for threat hunting and further investigation.
- Assess potential confidentiality, integrity, and availability impacts.
- Recommend containment, eradication, and recovery actions.

## Data Sources

The investigation uses the following security telemetry:

| Data Source                | Investigation Focus                             |
| -------------------------- | ----------------------------------------------- |
| DeviceLogonEvents          | Interactive and remote authentication           |
| DeviceProcessEvents        | Process and command-line activity               |
| DeviceRegistryEvents       | Registry changes and persistence                |
| DeviceNetworkEvents        | Network connections and suspicious destinations |
| DeviceFileEvents           | File creation, modification, and deletion       |
| MySQL Audit Authentication | Database authentication and source IPs          |
| MySQL Audit Query Logs     | SQL queries and destructive operations          |
| NTANetAnalytics            | Network traffic and connection analysis         |

## Tools & Technologies

- Microsoft Defender Advanced Hunting
- Kusto Query Language (KQL)
- MySQL Audit Logs
- CSV Log Analysis
- SOC Incident Response Methodology
- Digital Forensics and Threat Intelligence

## Key Investigation Findings

The supplied audit evidence includes:

- Successful remote MySQL authentication using the `root` account.
- Suspicious database activity originating from a remote IP address.
- Multiple `DROP DATABASE` statements.
- Creation and population of a ransom-related database table.
- MySQL binary-log reset and purge commands.
- Ransom-related identifiers and payment instructions.

Findings are documented according to the available evidence. Activities that cannot be independently verified are explicitly identified as undetermined.

## Incident Response Lifecycle

The investigation follows these stages:

1. **Preparation & Detection** – Review available security telemetry and identify suspicious activity.
2. **Analysis** – Correlate authentication, SQL query, endpoint, and network events.
3. **Containment** – Identify recommended actions to isolate affected assets and restrict unauthorized access.
4. **Eradication** – Document recommended removal of unauthorized access and persistence mechanisms.
5. **Recovery** – Identify recovery considerations, including database restoration and validation.
6. **Post-Incident Review** – Document lessons learned and prioritized security improvements.

## Deliverables

- Incident investigation report.
- Evidence-based attack timeline.
- IOC identification and documentation.
- KQL threat-hunting queries.
- Impact assessment.
- Root cause analysis and identified evidence gaps.
- Incident response and remediation recommendations.

## Disclaimer

This project is intended for cybersecurity education, SOC analyst portfolio development, and defensive security research. Findings are based exclusively on the supplied investigation logs. Unverified activities and unknown incident details are clearly identified rather than assumed.





