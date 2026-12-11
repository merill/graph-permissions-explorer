# HealthMonitoringAlert.Read.All

> Allows the app to read all scenario health monitoring alerts

Source: https://graphpermissions.merill.net/permission/HealthMonitoringAlert.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read all scenario health monitoring alert
- Description: Allows the app to read all scenario health monitoring alerts, without a signed-in user.
- ID: 5183ed5d-b7f8-4e9a-915e-dafb46b9cb62
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all scenario health monitoring alerts
- Description: Allows the app to read all scenario health monitoring alerts
- ID: 74b4ff32-4917-4536-a66d-38a4861e6220
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/reports/healthMonitoring/alerts` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportHealthMonitoringAlert |
| GET | `/reports/healthMonitoring/alerts/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportHealthMonitoringAlert |

## Data it exposes

- [alert](https://learn.microsoft.com/graph/api/resources/healthmonitoring-alert?view=graph-rest-1.0)
- [directoryObjectImpactSummary](https://learn.microsoft.com/graph/api/resources/healthmonitoring-directoryobjectimpactsummary?view=graph-rest-1.0)
