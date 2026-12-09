# SharePointCrossTenantMigration.Manage.All

> Allows the app to read, write and manage your tenant's SharePoint Cross-Tenant migration settings and tasks, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/SharePointCrossTenantMigration.Manage.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read, write and manage SharePoint Cross-Tenant migration settings and tasks
- Description: Allows the app to read, write and manage your tenant's SharePoint Cross-Tenant migration settings and tasks, without a signed-in user.
- ID: a0521574-fcd8-4742-b29c-f796df57ea70
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read, write and manage SharePoint Cross-Tenant migration settings and tasks
- Description: Allows the app to read, write and manage your tenant's SharePoint Cross-Tenant migration settings and tasks, on behalf of the signed-in user.
- ID: c608c170-08b5-466b-a8fe-0b4074b01613
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/solutions/sharePoint/migrations/crossOrganizationGroupMappings` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/solutions/sharepoint/migrations/crossorganizationmigrationapps` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/solutions/sharepoint/migrations/crossorganizationmigrationapps/{id}/unregister` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/solutions/sharePoint/migrations/crossOrganizationMigrationTasks` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/solutions/sharePoint/migrations/crossOrganizationMigrationTasks/{id}/cancel` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/solutions/sharePoint/migrations/crossOrganizationUserMappings` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [deleted](https://learn.microsoft.com/graph/api/resources/deleted?view=graph-rest-1.0)
- [identity](https://learn.microsoft.com/graph/api/resources/identity?view=graph-rest-1.0)
- [sharePointGroupIdentityMapping](https://learn.microsoft.com/graph/api/resources/sharepointgroupidentitymapping?view=graph-rest-1.0)
- [sharePointIdentityMapping](https://learn.microsoft.com/graph/api/resources/sharepointidentitymapping?view=graph-rest-1.0)
- [sharePointIdentityMappingGroupMigrationData](https://learn.microsoft.com/graph/api/resources/sharepointidentitymappinggroupmigrationdata?view=graph-rest-1.0)
- [sharePointIdentityMappingUserMigrationData](https://learn.microsoft.com/graph/api/resources/sharepointidentitymappingusermigrationdata?view=graph-rest-1.0)
- [sharePointMigrationTask](https://learn.microsoft.com/graph/api/resources/sharepointmigrationtask?view=graph-rest-1.0)
- [sharePointMigrationTaskParameters](https://learn.microsoft.com/graph/api/resources/sharepointmigrationtaskparameters?view=graph-rest-1.0)
- [sharePointUserIdentityMapping](https://learn.microsoft.com/graph/api/resources/sharepointuseridentitymapping?view=graph-rest-1.0)
- [userIdentity](https://learn.microsoft.com/graph/api/resources/useridentity?view=graph-rest-1.0)
