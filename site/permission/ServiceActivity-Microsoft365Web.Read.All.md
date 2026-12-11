# ServiceActivity-Microsoft365Web.Read.All

> Allows the app to read all Microsoft 365 Web service activity, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ServiceActivity-Microsoft365Web.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read all Microsoft 365 Web service activity
- Description: Allows the app to read all Microsoft 365 Web service activity, without a signed-in user.
- ID: c766cb16-acc4-4663-ba09-6eedef5876c5
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all Microsoft 365 Web service activity
- Description: Allows the app to read all Microsoft 365 Web service activity, on behalf of the signed-in user.
- ID: d74c75b1-d5a9-479d-902d-92f8f99182c1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/reports/serviceActivity/getActiveUserMetricsForExcelWeb` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getActiveUserMetricsForExcelWeb(inclusiveStartDateTime={id},exclusiveEndDateTime={id},aggregationIntervalInMinutes={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportServiceActivityActiveUserMetricForExcelWeb |
| GET | `/reports/serviceActivity/getActiveUserMetricsForOneNoteWeb` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getActiveUserMetricsForOneNoteWeb(inclusiveStartDateTime={id},exclusiveEndDateTime={id},aggregationIntervalInMinutes={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportServiceActivityActiveUserMetricForOneNoteWeb |
| GET | `/reports/serviceActivity/getActiveUserMetricsForPowerPointWeb` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getActiveUserMetricsForPowerPointWeb(inclusiveStartDateTime={id},exclusiveEndDateTime={id},aggregationIntervalInMinutes={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportServiceActivityActiveUserMetricForPowerPointWeb |
| GET | `/reports/serviceActivity/getActiveUserMetricsForVisioWeb` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getActiveUserMetricsForVisioWeb(inclusiveStartDateTime={id},exclusiveEndDateTime={id},aggregationIntervalInMinutes={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportServiceActivityActiveUserMetricForVisioWeb |
| GET | `/reports/serviceActivity/getActiveUserMetricsForWordWeb` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getActiveUserMetricsForWordWeb(inclusiveStartDateTime={id},exclusiveEndDateTime={id},aggregationIntervalInMinutes={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportServiceActivityActiveUserMetricForWordWeb |

## Data it exposes

- [serviceActivityValueMetric](https://learn.microsoft.com/graph/api/resources/serviceactivityvaluemetric?view=graph-rest-1.0)
