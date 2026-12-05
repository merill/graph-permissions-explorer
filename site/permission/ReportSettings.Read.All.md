# ReportSettings.Read.All

> Allows the app to read admin report settings, such as whether to display concealed information in reports, on behalf of the signed-in user

Source: https://graphpermissions.merill.net/permission/ReportSettings.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read all admin report settings
- Description: Allows the app to read all admin report settings, such as whether to display concealed information in reports, without a signed-in user.
- ID: ee353f83-55ef-4b78-82da-555bfa2b4b95
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read admin report settings
- Description: Allows the app to read admin report settings, such as whether to display concealed information in reports, on behalf of the signed-in user
- ID: 84fac5f4-33a9-4100-aa38-a20c6d29e5e7
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/reportSettings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminReportSetting, Get-MgBetaAdminReportSetting |
| GET | `/admin/reportSettings/sharePoint/apiUsageReportMetrics` | beta | Delegated | Delegated |  | Get-MgBetaAdminReportSettingSharePointApiUsageReportMetric |

## Data it exposes

- [adminReportSettings](https://learn.microsoft.com/graph/api/resources/adminreportsettings?view=graph-rest-1.0)
- [apiUsageReportEnablementStatus](https://learn.microsoft.com/graph/api/resources/apiusagereportenablementstatus?view=graph-rest-1.0)
