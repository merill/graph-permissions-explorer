# Community.ReadWrite.All

> Allows the app to create Viva Engage communities and read all community properties on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Community.ReadWrite.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read and write all Viva Engage communities
- Description: Allows the app to create Viva Engage communities, read all community properties, update community properties, and delete communities without a signed-in user.
- ID: 35d59e32-eab5-4553-9345-abb62b4c703c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all Viva Engage communities
- Description: Allows the app to create Viva Engage communities and read all community properties on behalf of the signed-in user.
- ID: 9e69467d-e0e2-402b-a926-3d796990197f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/employeeExperience/communities` | v1.0, beta | Application, Delegated |  | Community.Read.All (Application) |  |
| POST | `/employeeExperience/communities` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/employeeExperience/communities/{id}` | v1.0, beta | Application, Delegated |  | Community.Read.All (Application) |  |
| PATCH | `/employeeExperience/communities/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/employeeExperience/communities/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/employeeexperience/engagementasyncoperations` | v1.0, beta | Application, Delegated |  | Community.Read.All (Application) |  |
| GET | `/employeeExperience/engagementAsyncOperations/{id}` | v1.0, beta | Application, Delegated |  | Community.Read.All (Application) |  |

## Data it exposes

- [community](https://learn.microsoft.com/graph/api/resources/community?view=graph-rest-1.0)
- [engagementAsyncOperation](https://learn.microsoft.com/graph/api/resources/engagementasyncoperation?view=graph-rest-1.0)
