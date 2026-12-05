# RemoteTenantGroups.Read.All

> Allows the app to read available properties of remoteTenantGroups, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/RemoteTenantGroups.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read RemoteTenantGroups information
- Description: Allows the app to read available properties on remoteTenantGroups, without a signed-in user.
- ID: faa08cc0-0dcd-4ea9-9f9c-8b16f842b36e
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read RemoteTenantGroups information
- Description: Allows the app to read available properties of remoteTenantGroups, on behalf of the signed-in user.
- ID: d207fff0-6e36-4360-a23b-495e23b60385
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/remoteTenantGroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryRemoteTenantGroup, Get-MgBetaDirectoryRemoteTenantGroup |
| GET | `/directory/remoteTenantGroups/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryRemoteTenantGroup, Get-MgBetaDirectoryRemoteTenantGroup |

## Data it exposes

- [remoteTenantGroup](https://learn.microsoft.com/graph/api/resources/remotetenantgroup?view=graph-rest-1.0)
