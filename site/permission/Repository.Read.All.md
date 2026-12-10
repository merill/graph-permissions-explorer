# Repository.Read.All

> Allows the app to read connected security content source-control repositories and their deployment status, and to discover candidate repositories accessible with a supplied provider credential, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Repository.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read security content repositories
- Description: Allows the app to read connected security content source-control repositories and their deployment status, and to discover candidate repositories accessible with a supplied provider credential, on behalf of the signed-in user.
- ID: a9750a17-f46d-45ed-b6b6-42d988745301
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/contentManagement/repositories` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/contentManagement/repositories/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/security/contentManagement/repositories/microsoft.graph.security.contentManagement.discoverAvailableRepositories` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [contentManagementRepository](https://learn.microsoft.com/graph/api/resources/security-contentmanagement-contentmanagementrepository?view=graph-rest-1.0)
- [discoveredRepository](https://learn.microsoft.com/graph/api/resources/security-contentmanagement-discoveredrepository?view=graph-rest-1.0)
- [repositoryAccessCredential](https://learn.microsoft.com/graph/api/resources/security-contentmanagement-repositoryaccesscredential?view=graph-rest-1.0)
