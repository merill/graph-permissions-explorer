# Repository.ReadWrite.All

> Allows the app to read and manage connected security content source-control repositories, including connecting and disconnecting repositories, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Repository.ReadWrite.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write security content repositories
- Description: Allows the app to read and manage connected security content source-control repositories, including connecting and disconnecting repositories, on behalf of the signed-in user.
- ID: f0125870-9fec-449f-8cad-2418f0af0b16
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/contentManagement/repositories` | beta | Application, Delegated |  | Repository.Read.All (Application) |  |
| GET | `/security/contentManagement/repositories/{id}` | beta | Application, Delegated |  | Repository.Read.All (Application) |  |
| POST | `/security/contentManagement/repositories/{id}/microsoft.graph.security.contentManagement.disconnect` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/security/contentManagement/repositories/{id}/microsoft.graph.security.contentManagement.modify` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/security/contentManagement/repositories/microsoft.graph.security.contentManagement.connect` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/security/contentManagement/repositories/microsoft.graph.security.contentManagement.discoverAvailableRepositories` | beta | Application, Delegated |  | Repository.Read.All (Application) |  |

## Data it exposes

- [enums-security-contentmanagement](https://learn.microsoft.com/graph/api/resources/enums-security-contentmanagement?view=graph-rest-1.0)
- [contentManagementRepository](https://learn.microsoft.com/graph/api/resources/security-contentmanagement-contentmanagementrepository?view=graph-rest-1.0)
- [deploymentIdentity](https://learn.microsoft.com/graph/api/resources/security-contentmanagement-deploymentidentity?view=graph-rest-1.0)
- [deploymentScope](https://learn.microsoft.com/graph/api/resources/security-contentmanagement-deploymentscope?view=graph-rest-1.0)
- [discoveredRepository](https://learn.microsoft.com/graph/api/resources/security-contentmanagement-discoveredrepository?view=graph-rest-1.0)
- [repositoryAccessCredential](https://learn.microsoft.com/graph/api/resources/security-contentmanagement-repositoryaccesscredential?view=graph-rest-1.0)
- [repositoryDisconnectResult](https://learn.microsoft.com/graph/api/resources/security-contentmanagement-repositorydisconnectresult?view=graph-rest-1.0)
- [repositorySettings](https://learn.microsoft.com/graph/api/resources/security-contentmanagement-repositorysettings?view=graph-rest-1.0)
