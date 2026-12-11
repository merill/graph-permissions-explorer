# SynchronizationMetadata.Read.OwnedBy

> Allows the app to read synchronization job metadata and object connection linkage information only for provisioning jobs associated with (owned by) its service principals.

Source: https://graphpermissions.merill.net/permission/SynchronizationMetadata.Read.OwnedBy.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read synchronization metadata for owned provisioning jobs
- Description: Allows the app to read synchronization job metadata and object connection linkage information only for provisioning jobs associated with (owned by) its service principals.
- ID: 7090aa1b-99c0-444b-b40b-528bd2f35087
- Admin consent required: Yes
- Microsoft privilege level: unknown


## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/servicePrincipals/{id}/synchronization/jobs/{id}/objectConnections/{id}` | beta | Application | Application |  |  |

## Data it exposes

- [objectConnection](https://learn.microsoft.com/graph/api/resources/synchronization-objectconnection?view=graph-rest-1.0)
- [synchronizationJob](https://learn.microsoft.com/graph/api/resources/synchronization-synchronizationjob?view=graph-rest-1.0)
