# ServiceActivity-Exchange.Read.All

> Allows the app to read all Exchange service activity, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ServiceActivity-Exchange.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read all Exchange service activity
- Description: Allows the app to read all Exchange service activity, without a signed-in user.
- ID: 2b655018-450a-4845-81e7-d603b1ebffdb
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all Exchange service activity
- Description: Allows the app to read all Exchange service activity, on behalf of the signed-in user.
- ID: 1fe7aa48-9373-4a47-8df3-168335e0f4c9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (18)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/reports/serviceActivity/getActiveUserMetricsForDesktopMailByReadEmail` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getActiveUserMetricsForDesktopMailByReadEmail(inclusiveStartDateTime={id},exclusiveEndDateTime={id},aggregationIntervalInMinutes={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportServiceActivityActiveUserMetricForDesktopMailByReadEmail |
| GET | `/reports/serviceActivity/getActiveUserMetricsForEmailByModernAuthentication` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getActiveUserMetricsForEmailByModernAuthentication(inclusiveStartDateTime={id},exclusiveEndDateTime={id},aggregationIntervalInMinutes={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportServiceActivityActiveUserMetricForEmailByModernAuthentication |
| GET | `/reports/serviceActivity/getActiveUserMetricsForiOSOrAndroidMailByReadEmail` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getActiveUserMetricsForiOSOrAndroidMailByReadEmail(inclusiveStartDateTime={id},exclusiveEndDateTime={id},aggregationIntervalInMinutes={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportServiceActivityActiveUserMetricForiOsorAndroidMailByReadEmail |
| GET | `/reports/serviceActivity/getActiveUserMetricsForOutlookMacByReadEmail` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getActiveUserMetricsForOutlookMacByReadEmail(inclusiveStartDateTime={id},exclusiveEndDateTime={id},aggregationIntervalInMinutes={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportServiceActivityActiveUserMetricForOutlookMacByReadEmail |
| GET | `/reports/serviceActivity/getActiveUserMetricsForOutlookMobileByReadEmail` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getActiveUserMetricsForOutlookMobileByReadEmail(inclusiveStartDateTime={id},exclusiveEndDateTime={id},aggregationIntervalInMinutes={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportServiceActivityActiveUserMetricForOutlookMobileByReadEmail |
| GET | `/reports/serviceActivity/getActiveUserMetricsForOutlookWebByAppOpening` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getActiveUserMetricsForOutlookWebByAppOpening(inclusiveStartDateTime={id},exclusiveEndDateTime={id},aggregationIntervalInMinutes={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportServiceActivityActiveUserMetricForOutlookWebByAppOpening |
| GET | `/reports/serviceActivity/getActiveUserMetricsForOutlookWebByReadEmail` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getActiveUserMetricsForOutlookWebByReadEmail(inclusiveStartDateTime={id},exclusiveEndDateTime={id},aggregationIntervalInMinutes={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportServiceActivityActiveUserMetricForOutlookWebByReadEmail |
| GET | `/reports/serviceActivity/getConnectivityMetricsForExchange` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getConnectivityMetricsForExchange(inclusiveStartDateTime={id},exclusiveEndDateTime={id},aggregationIntervalInMinutes={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportServiceActivityConnectivityMetricForExchange |
| GET | `/reports/serviceActivity/getMessageVolumeMetricsForEmailDelivery` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/serviceActivity/getMessageVolumeMetricsForEmailDelivery(inclusiveStartDateTime={id},exclusiveEndDateTime={id},aggregationIntervalInMinutes={id})` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportServiceActivityMessageVolumeMetricForEmailDelivery |

## Data it exposes

- [serviceActivityPerformanceMetric](https://learn.microsoft.com/graph/api/resources/serviceactivityperformancemetric?view=graph-rest-1.0)
- [serviceActivityValueMetric](https://learn.microsoft.com/graph/api/resources/serviceactivityvaluemetric?view=graph-rest-1.0)
