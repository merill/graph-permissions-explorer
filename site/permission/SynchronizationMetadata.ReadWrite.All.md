# SynchronizationMetadata.ReadWrite.All

> Allows the app to read, delete object connections, and manage synchronization job metadata and linkage information across all service principal provisioning jobs the signed-in user can access.

Source: https://graphpermissions.merill.net/permission/SynchronizationMetadata.ReadWrite.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read and manage synchronization metadata for all provisioning jobs
- Description: Allows the app to read, delete object connections, and manage synchronization job metadata and linkage information across all service principal provisioning jobs in the organization, without a signed-in user.
- ID: 71a8afcf-c9ac-4704-a49c-a2520ddfc6d8
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Read and manage synchronization metadata that you can access
- Description: Allows the app to read, delete object connections, and manage synchronization job metadata and linkage information across all service principal provisioning jobs the signed-in user can access.
- ID: 024b13ed-0f01-4565-8f66-a79471c51cf4
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| DELETE | `/servicePrincipals/{id}/synchronization/jobs/{id}/objectConnections/{id}` | beta | Application, Delegated | Delegated | SynchronizationMetadata.ReadWrite.OwnedBy (Application) |  |

## Data it exposes

- [objectConnection](https://learn.microsoft.com/graph/api/resources/synchronization-objectconnection?view=graph-rest-1.0)
- [synchronizationJob](https://learn.microsoft.com/graph/api/resources/synchronization-synchronizationjob?view=graph-rest-1.0)
