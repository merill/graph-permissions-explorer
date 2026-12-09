# OnPremDirectorySynchronization.ReadWrite.All

> Allows the app to read and write all on-premises directory synchronization information for the organization, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/OnPremDirectorySynchronization.ReadWrite.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read and write all on-premises directory synchronization information
- Description: Allows the app to read and write all on-premises directory synchronization information for the organization, without a signed-in user.
- ID: c22a92cc-79bf-4bb1-8b6c-e0a05d3d80ce
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read and write all on-premises directory synchronization information
- Description: Allows the app to read and write all on-premises directory synchronization information for the organization, on behalf of the signed-in user.
- ID: c2d95988-7604-4ba1-aaed-38a5f82a51c7
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/onPremisesSynchronization` | v1.0, beta | Delegated |  | OnPremDirectorySynchronization.Read.All (Delegated) | Get-MgDirectoryOnPremiseSynchronization, Get-MgBetaDirectoryOnPremiseSynchronization |
| GET | `/directory/onpremisessynchronization/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryOnPremiseSynchronization, Get-MgBetaDirectoryOnPremiseSynchronization |
| PATCH | `/directory/onPremisesSynchronization/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgDirectoryOnPremiseSynchronization, Update-MgBetaDirectoryOnPremiseSynchronization |
| GET | `/directory/onPremisesSynchronization/{id}/accounts` | v1.0, beta | Delegated |  | OnPremDirectorySynchronization.Read.All (Delegated) |  |
| POST | `/directory/onPremisesSynchronization/{id}/accounts` | v1.0, beta | Delegated | Delegated |  |  |
| PATCH | `/directory/onpremisessynchronization/{id}/accounts/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/directory/onPremisesSynchronization/{id}/accounts/{id}` | v1.0, beta | Delegated |  | OnPremDirectorySynchronization.Read.All (Delegated) |  |
| DELETE | `/directory/onPremisesSynchronization/{id}/accounts/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/directory/onPremisesSynchronization/{id}/accounts/{id}/resetPassword` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [onPremisesDirectorySynchronization](https://learn.microsoft.com/graph/api/resources/onpremisesdirectorysynchronization?view=graph-rest-1.0)
- [onPremisesDirectorySynchronizationConfiguration](https://learn.microsoft.com/graph/api/resources/onpremisesdirectorysynchronizationconfiguration?view=graph-rest-1.0)
- [onPremisesDirectorySynchronizationFeature](https://learn.microsoft.com/graph/api/resources/onpremisesdirectorysynchronizationfeature?view=graph-rest-1.0)
