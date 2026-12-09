# DeviceLocalCredential.Read.All

> Allows the app to read device local credential properties including passwords, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/DeviceLocalCredential.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read device local credential passwords
- Description: Allows the app to read device local credential properties including passwords, without a signed-in user.
- ID: 884b599e-4d48-43a5-ba94-15c414d00588
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read device local credential passwords
- Description: Allows the app to read device local credential properties including passwords, on behalf of the signed-in user.
- ID: 280b3b69-0437-44b1-bc20-3b2fca1ee3e9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/devicelocalcredentials` | beta | Application, Delegated |  | DeviceLocalCredential.ReadBasic.All (Application) |  |
| GET | `/devicelocalcredentials/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/directory/deviceLocalCredentials` | v1.0, beta | Application, Delegated |  | DeviceLocalCredential.ReadBasic.All (Application) | Get-MgDirectoryDeviceLocalCredential, Get-MgBetaDirectoryDeviceLocalCredential |
| GET | `/directory/deviceLocalCredentials/{id}` | v1.0, beta | Application, Delegated |  | DeviceLocalCredential.ReadBasic.All (Application) | Get-MgDirectoryDeviceLocalCredential, Get-MgBetaDirectoryDeviceLocalCredential |

## Data it exposes

- [deviceLocalCredential](https://learn.microsoft.com/graph/api/resources/devicelocalcredential?view=graph-rest-1.0)
- [deviceLocalCredentialInfo](https://learn.microsoft.com/graph/api/resources/devicelocalcredentialinfo?view=graph-rest-1.0)
