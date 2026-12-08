# SharePointTenantSettings.ReadWrite.All

> Allows the application to read and change the tenant-level settings of SharePoint and OneDrive on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/SharePointTenantSettings.ReadWrite.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read and change SharePoint and OneDrive tenant settings
- Description: Allows the application to read and change the tenant-level settings of SharePoint and OneDrive, without a signed-in user.
- ID: 19b94e34-907c-4f43-bde9-38b1909ed408
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and change SharePoint and OneDrive tenant settings
- Description: Allows the application to read and change the tenant-level settings of SharePoint and OneDrive on behalf of the signed-in user.
- ID: aa07f155-3612-49b8-a147-6c590df35536
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/sharepoint/settings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminSharepointSetting, Get-MgBetaAdminSharepointSetting |
| PATCH | `/admin/sharepoint/settings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgAdminSharepointSetting, Update-MgBetaAdminSharepointSetting |

## Data it exposes

- [idleSessionSignOut](https://learn.microsoft.com/graph/api/resources/idlesessionsignout?view=graph-rest-1.0)
- [sharepointSettings](https://learn.microsoft.com/graph/api/resources/sharepointsettings?view=graph-rest-1.0)
