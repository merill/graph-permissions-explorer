# SynchronizationMetadata.ReadWrite.OwnedBy

> Allows the app to read, delete object connections, and manage synchronization job metadata and linkage information only for provisioning jobs associated with (owned by) its service principals.

Source: https://graphpermissions.merill.net/permission/SynchronizationMetadata.ReadWrite.OwnedBy.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read and manage synchronization metadata for owned provisioning jobs
- Description: Allows the app to read, delete object connections, and manage synchronization job metadata and linkage information only for provisioning jobs associated with (owned by) its service principals.
- ID: dc64b9ee-d7b6-4de6-97d3-189051d1c773
- Admin consent required: Yes
- Microsoft privilege level: unknown


## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| DELETE | `/servicePrincipals/{id}/synchronization/jobs/{id}/objectConnections/{id}` | beta | Application | Application |  |  |

## Data it exposes

- [objectConnection](https://learn.microsoft.com/graph/api/resources/synchronization-objectconnection?view=graph-rest-1.0)
- [synchronizationJob](https://learn.microsoft.com/graph/api/resources/synchronization-synchronizationjob?view=graph-rest-1.0)
