# SharePointTenantSettings.Read.All

> Allows the application to read the tenant-level settings in SharePoint and OneDrive on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/SharePointTenantSettings.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read SharePoint and OneDrive tenant settings
- Description: Allows the application to read the tenant-level settings of SharePoint and OneDrive, without a signed-in user.
- ID: 83d4163d-a2d8-4d3b-9695-4ae3ca98f888
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read SharePoint and OneDrive tenant settings
- Description: Allows the application to read the tenant-level settings in SharePoint and OneDrive on behalf of the signed-in user.
- ID: 2ef70e10-5bfd-4ede-a5f6-67720500b258
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/sharepoint/settings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAdminSharepointSetting, Get-MgBetaAdminSharepointSetting |

## Data it exposes

- [sharepointSettings](https://learn.microsoft.com/graph/api/resources/sharepointsettings?view=graph-rest-1.0)
