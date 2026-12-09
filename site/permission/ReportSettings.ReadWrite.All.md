# ReportSettings.ReadWrite.All

> Allows the app to read and update admin report settings, such as whether to display concealed information in reports, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ReportSettings.ReadWrite.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read and write all admin report settings
- Description: Allows the app to read and update all admin report settings, such as whether to display concealed information in reports, without a signed-in user.
- ID: 2a60023f-3219-47ad-baa4-40e17cd02a1d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write admin report settings
- Description: Allows the app to read and update admin report settings, such as whether to display concealed information in reports, on behalf of the signed-in user.
- ID: b955410e-7715-4a88-a940-dfd551018df3
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/reportSettings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminReportSetting, Get-MgBetaAdminReportSetting |
| PATCH | `/admin/reportSettings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgAdminReportSetting, Update-MgBetaAdminReportSetting |
| POST | `/admin/reportSettings/sharePoint/disableApiUsageReport` | beta | Delegated | Delegated |  | Disable-MgBetaAdminReportSettingSharePointApiUsageReport |
| POST | `/admin/reportSettings/sharePoint/enableApiUsageReport` | beta | Delegated | Delegated |  | Enable-MgBetaAdminReportSettingSharePointApiUsageReport |

## Data it exposes

- [adminReportSettings](https://learn.microsoft.com/graph/api/resources/adminreportsettings?view=graph-rest-1.0)
- [apiUsageReportEnablementStatus](https://learn.microsoft.com/graph/api/resources/apiusagereportenablementstatus?view=graph-rest-1.0)
