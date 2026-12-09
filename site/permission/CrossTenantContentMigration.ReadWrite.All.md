# CrossTenantContentMigration.ReadWrite.All

> Allows the app to read and write your tenant's all cross tenant content migration job details on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CrossTenantContentMigration.ReadWrite.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read and write all cross tenant content migration job details
- Description: Allows the app to read and write your tenant's all cross tenant content migration job details without a signed-in user.
- ID: c5a29fd1-4629-4f52-8316-4d639ffa95d0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all cross tenant content migration job details
- Description: Allows the app to read and write your tenant's all cross tenant content migration job details on behalf of the signed-in user.
- ID: 0569b6eb-c9e3-4dc6-a998-6df963be6689
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (23)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/solutions/migrations/crossTenantMigrationJobs` | v1.0, beta | Application, Delegated |  | CrossTenantContentMigration.Read.All (Application) | Get-MgBetaCrossTenantMigrationJob |
| POST | `/solutions/migrations/crossTenantMigrationJobs` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgBetaCrossTenantMigrationJob |
| GET | `/solutions/migrations/crosstenantmigrationjobs('{id}')` | v1.0, beta | Application, Delegated |  | CrossTenantContentMigration.Read.All (Application) |  |
| PATCH | `/solutions/migrations/crosstenantmigrationjobs('{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/solutions/migrations/crosstenantmigrationjobs('{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/solutions/migrations/crosstenantmigrationjobs('{id}')/cancel` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/migrations/crosstenantmigrationjobs('{id}')/groups` | v1.0, beta | Application, Delegated |  | CrossTenantContentMigration.Read.All (Application) |  |
| GET | `/solutions/migrations/crosstenantmigrationjobs('{id}')/groups('{id}')` | v1.0, beta | Application, Delegated |  | CrossTenantContentMigration.Read.All (Application) |  |
| POST | `/solutions/migrations/crosstenantmigrationjobs('{id}')/groups('{id}')/cancel` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/solutions/migrations/crosstenantmigrationjobs('{id}')/migrate` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/migrations/crosstenantmigrationjobs('{id}')/users` | v1.0, beta | Application, Delegated |  | CrossTenantContentMigration.Read.All (Application) |  |
| GET | `/solutions/migrations/crosstenantmigrationjobs('{id}')/users('{id}')` | v1.0, beta | Application, Delegated |  | CrossTenantContentMigration.Read.All (Application) |  |
| POST | `/solutions/migrations/crosstenantmigrationjobs('{id}')/users('{id}')/cancel` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/solutions/migrations/crosstenantmigrationjobs('{id}')/validate` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/migrations/crossTenantMigrationJobs/{id}` | v1.0, beta | Application, Delegated |  | CrossTenantContentMigration.Read.All (Application) | Get-MgBetaCrossTenantMigrationJob |
| PATCH | `/solutions/migrations/crossTenantMigrationJobs/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgBetaCrossTenantMigrationJob |
| DELETE | `/solutions/migrations/crossTenantMigrationJobs/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaCrossTenantMigrationJob |
| POST | `/solutions/migrations/crossTenantMigrationJobs/{id}/cancel` | v1.0, beta | Application, Delegated | Application, Delegated |  | Stop-MgBetaCrossTenantMigrationJob |
| POST | `/solutions/migrations/crossTenantMigrationJobs/{id}/migrate` | v1.0, beta | Application, Delegated | Application, Delegated |  | Move-MgBetaCrossTenantMigrationJob |
| GET | `/solutions/migrations/crossTenantMigrationJobs/{id}/users` | v1.0, beta | Application, Delegated |  | CrossTenantContentMigration.Read.All (Application) | Get-MgBetaCrossTenantMigrationJobUser |
| GET | `/solutions/migrations/crossTenantMigrationJobs/{id}/users/{id}` | v1.0, beta | Application, Delegated |  | CrossTenantContentMigration.Read.All (Application) | Get-MgBetaCrossTenantMigrationJobUser |
| POST | `/solutions/migrations/crossTenantMigrationJobs/{id}/users/{id}/cancel` | v1.0, beta | Application, Delegated | Application, Delegated |  | Stop-MgBetaCrossTenantMigrationJobUser |
| POST | `/solutions/migrations/crossTenantMigrationJobs/{id}/validate` | v1.0, beta | Application, Delegated | Application, Delegated |  | Test-MgBetaCrossTenantMigrationJob |

## Data it exposes

- [crossTenantMigrationCancelResponse](https://learn.microsoft.com/graph/api/resources/crosstenantmigrationcancelresponse?view=graph-rest-1.0)
- [crossTenantMigrationJob](https://learn.microsoft.com/graph/api/resources/crosstenantmigrationjob?view=graph-rest-1.0)
- [crossTenantMigrationServiceStatusDetails](https://learn.microsoft.com/graph/api/resources/crosstenantmigrationservicestatusdetails?view=graph-rest-1.0)
- [crossTenantMigrationTask](https://learn.microsoft.com/graph/api/resources/crosstenantmigrationtask?view=graph-rest-1.0)
- [exchangeOnlineCrossTenantMigrationSettings](https://learn.microsoft.com/graph/api/resources/exchangeonlinecrosstenantmigrationsettings?view=graph-rest-1.0)
