# DeviceLocalCredential.ReadBasic.All

> Allows the app to read device local credential properties excluding passwords, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/DeviceLocalCredential.ReadBasic.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read device local credential properties
- Description: Allows the app to read device local credential properties excluding passwords, without a signed-in user.
- ID: db51be59-e728-414b-b800-e0f010df1a79
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read device local credential properties
- Description: Allows the app to read device local credential properties excluding passwords, on behalf of the signed-in user.
- ID: 9917900e-410b-4d15-846e-42a357488545
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/devicelocalcredentials` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/directory/deviceLocalCredentials` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryDeviceLocalCredential, Get-MgBetaDirectoryDeviceLocalCredential |
| GET | `/directory/deviceLocalCredentials/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryDeviceLocalCredential, Get-MgBetaDirectoryDeviceLocalCredential |

## Data it exposes

- [deviceLocalCredential](https://learn.microsoft.com/graph/api/resources/devicelocalcredential?view=graph-rest-1.0)
- [deviceLocalCredentialInfo](https://learn.microsoft.com/graph/api/resources/devicelocalcredentialinfo?view=graph-rest-1.0)
