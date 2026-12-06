# HealthMonitoringAlert.ReadWrite.All

> Allows the app to read and write all scenario monitoring alerts, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/HealthMonitoringAlert.ReadWrite.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read and write all scenario monitoring alerts
- Description: Allows the app to read and write all scenario monitoring alerts, without a signed-in user.
- ID: ac29eb50-f2f9-4518-a117-4bef18e84c7d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all scenario monitoring alerts
- Description: Allows the app to read and write all scenario monitoring alerts, on behalf of the signed-in user.
- ID: b7c60f27-2195-4d5f-96a7-6b98bdfd9664
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/reports/healthMonitoring/alerts/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportHealthMonitoringAlert |
| PATCH | `/reports/healthMonitoring/alerts/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaReportHealthMonitoringAlert |

## Data it exposes

- [alert](https://learn.microsoft.com/graph/api/resources/healthmonitoring-alert?view=graph-rest-1.0)
- [directoryObjectImpactSummary](https://learn.microsoft.com/graph/api/resources/healthmonitoring-directoryobjectimpactsummary?view=graph-rest-1.0)
