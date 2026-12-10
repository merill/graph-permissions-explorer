# SharePointCrossTenantMigration.Read.All

> Allows the app to read your tenant's SharePoint Cross-Tenant migration settings and tasks, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/SharePointCrossTenantMigration.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read SharePoint Cross-Tenant migration settings and tasks
- Description: Allows the app to read your tenant's SharePoint Cross-Tenant migration settings and tasks, without a signed-in user.
- ID: f5fa52a5-b9ab-4dc3-885e-9e5b4a67068e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read SharePoint Cross-Tenant migration settings and tasks
- Description: Allows the app to read your tenant's SharePoint Cross-Tenant migration settings and tasks, on behalf of the signed-in user.
- ID: 00dcb678-f9af-4e73-acb1-4f1657364629
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/solutions/sharePoint/migrations/crossOrganizationGroupMappings(sourceGroupObjectId='{id}')` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/sharepoint/migrations/crossorganizationmigrationapps/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/sharepoint/migrations/crossOrganizationmigrationtasks` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/sharePoint/migrations/crossOrganizationMigrationTasks/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/sharePoint/migrations/crossOrganizationMigrationTasks/getBySourceGroupMailNickname(sourceGroupMailNickname='{id}')` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/sharePoint/migrations/crossOrganizationMigrationTasks/getBySourceSiteUrl(sourceSiteUrl='{id}')` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/sharePoint/migrations/crossOrganizationMigrationTasks/getBySourceUserPrincipalName(sourcePrincipalName='{id}')` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/solutions/sharePoint/migrations/crossOrganizationUserMappings(sourceUserPrincipalName='{id}')` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [sharePointGroupIdentityMapping](https://learn.microsoft.com/graph/api/resources/sharepointgroupidentitymapping?view=graph-rest-1.0)
- [sharePointMigrationTask](https://learn.microsoft.com/graph/api/resources/sharepointmigrationtask?view=graph-rest-1.0)
- [sharePointUserIdentityMapping](https://learn.microsoft.com/graph/api/resources/sharepointuseridentitymapping?view=graph-rest-1.0)
