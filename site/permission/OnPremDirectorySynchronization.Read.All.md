# OnPremDirectorySynchronization.Read.All

> Allows the app to read all on-premises directory synchronization information for the organization, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/OnPremDirectorySynchronization.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all on-premises directory synchronization information
- Description: Allows the app to read all on-premises directory synchronization information for the organization, without a signed-in user.
- ID: bb70e231-92dc-4729-aff5-697b3f04be95
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read all on-premises directory synchronization information
- Description: Allows the app to read all on-premises directory synchronization information for the organization, on behalf of the signed-in user.
- ID: f6609722-4100-44eb-b747-e6ca0536989d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/onPremisesSynchronization` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryOnPremiseSynchronization, Get-MgBetaDirectoryOnPremiseSynchronization |
| GET | `/directory/onPremisesSynchronization/{id}/accounts` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/directory/onPremisesSynchronization/{id}/accounts/{id}` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [onPremisesDirectorySynchronization](https://learn.microsoft.com/graph/api/resources/onpremisesdirectorysynchronization?view=graph-rest-1.0)
