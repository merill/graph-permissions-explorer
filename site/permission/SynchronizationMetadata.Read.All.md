# SynchronizationMetadata.Read.All

> Allows the app to read synchronization job metadata and object connection linkage information across all service principal provisioning jobs in the organization.

Source: https://graphpermissions.merill.net/permission/SynchronizationMetadata.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read synchronization metadata for all provisioning jobs
- Description: Allows the app to read synchronization job metadata and object connection linkage information across all service principal provisioning jobs in the organization, without a signed-in user.
- ID: 9c668bfa-7e4d-4ea4-9f0b-ba2d67cac55c
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read synchronization metadata that you can access
- Description: Allows the app to read synchronization job metadata and object connection linkage information across all service principal provisioning jobs in the organization.
- ID: 711dc0a5-feb5-4e98-958c-cce64a7f5c99
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/servicePrincipals/{id}/synchronization/jobs/{id}/objectConnections/{id}` | beta | Application, Delegated | Delegated | SynchronizationMetadata.Read.OwnedBy (Application) |  |

## Data it exposes

- [objectConnection](https://learn.microsoft.com/graph/api/resources/synchronization-objectconnection?view=graph-rest-1.0)
- [synchronizationJob](https://learn.microsoft.com/graph/api/resources/synchronization-synchronizationjob?view=graph-rest-1.0)
