# Community.Read.All

> Allows the app to list Viva Engage communities, and to read their properties on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Community.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read all Viva Engage communities
- Description: Allows the app to list Viva Engage communities, and to read their properties without a signed-in user.
- ID: 407f0cce-3212-441f-9f55-3bc91342cf86
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all Viva Engage communities
- Description: Allows the app to list Viva Engage communities, and to read their properties on behalf of the signed-in user.
- ID: 12ae2e92-14b5-47b2-babb-4e890bbedc0a
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/employeeExperience/communities` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/employeeExperience/communities/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/employeeexperience/engagementasyncoperations` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/employeeExperience/engagementAsyncOperations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [community](https://learn.microsoft.com/graph/api/resources/community?view=graph-rest-1.0)
- [engagementAsyncOperation](https://learn.microsoft.com/graph/api/resources/engagementasyncoperation?view=graph-rest-1.0)
