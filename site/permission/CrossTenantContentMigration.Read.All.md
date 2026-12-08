# CrossTenantContentMigration.Read.All

> Allows the app to read your tenant's all cross tenant content migration job details on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CrossTenantContentMigration.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read all cross tenant content migration job details
- Description: Allows the app to read your tenant's all cross tenant content migration job details without a signed-in user.
- ID: 0ef71a66-690d-439b-96ef-41705a240606
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all cross tenant content migration job details
- Description: Allows the app to read your tenant's all cross tenant content migration job details on behalf of the signed-in user.
- ID: b85f44c8-673a-4b31-a0c1-3070d0ae487e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/solutions/migrations/crossTenantMigrationJobs` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaCrossTenantMigrationJob |
| GET | `/solutions/migrations/crosstenantmigrationjobs('{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/migrations/crosstenantmigrationjobs('{id}')/groups` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/migrations/crosstenantmigrationjobs('{id}')/groups('{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/migrations/crosstenantmigrationjobs('{id}')/users` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/migrations/crosstenantmigrationjobs('{id}')/users('{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/migrations/crossTenantMigrationJobs/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaCrossTenantMigrationJob |
| GET | `/solutions/migrations/crossTenantMigrationJobs/{id}/users` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaCrossTenantMigrationJobUser |
| GET | `/solutions/migrations/crossTenantMigrationJobs/{id}/users/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaCrossTenantMigrationJobUser |

## Data it exposes

- [crossTenantMigrationJob](https://learn.microsoft.com/graph/api/resources/crosstenantmigrationjob?view=graph-rest-1.0)
- [crossTenantMigrationServiceStatusDetails](https://learn.microsoft.com/graph/api/resources/crosstenantmigrationservicestatusdetails?view=graph-rest-1.0)
- [crossTenantMigrationTask](https://learn.microsoft.com/graph/api/resources/crosstenantmigrationtask?view=graph-rest-1.0)
