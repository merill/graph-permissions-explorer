# ManagedTenants.Read.All

> Allows the app to read all managed tenant information on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ManagedTenants.Read.All.html
Data checked: 2026-12-11

## Permission types


### Delegated

- Display name: Read all managed tenant information
- Description: Allows the app to read all managed tenant information on behalf of the signed-in user.
- ID: dc34164e-6c4a-41a0-be89-3ae2fbad7cd3
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (34)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/managedtenant/auditevents` | beta | Delegated | Delegated |  |  |
| GET | `/tenantRelationships/managedTenants/auditEvents/{id}` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantAuditEvent |
| GET | `/tenantRelationships/managedTenants/managementActions` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantManagementAction |
| GET | `/tenantRelationships/managedTenants/managementActions/{id}` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantManagementAction |
| GET | `/tenantRelationships/managedTenants/managementActionTenantDeploymentStatuses` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantManagementActionTenantDeploymentStatus |
| GET | `/tenantRelationships/managedTenants/managementActionTenantDeploymentStatuses/{id}` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantManagementActionTenantDeploymentStatus |
| GET | `/tenantRelationships/managedTenants/managementIntents` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantManagementIntent |
| GET | `/tenantRelationships/managedTenants/managementIntents/{id}` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantManagementIntent |
| GET | `/tenantRelationships/managedTenants/managementTemplates` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantManagementTemplate |
| GET | `/tenantRelationships/managedTenants/managementTemplates/{id}` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantManagementTemplate |
| GET | `/tenantRelationships/managedTenants/myRoles` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantMyRole |
| GET | `/tenantrelationships/managedtenants/procedures` | beta | Delegated | Delegated |  |  |
| GET | `/tenantrelationships/managedtenants/procedures/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/tenantrelationships/managedtenants/procedurestepdefinitions` | beta | Delegated | Delegated |  |  |
| GET | `/tenantrelationships/managedtenants/procedurestepdefinitions/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/tenantrelationships/managedtenants/recordroot/offboardeduserrecords` | beta | Delegated | Delegated |  |  |
| GET | `/tenantrelationships/managedtenants/recordroot/offboardeduserrecords/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/tenantrelationships/managedtenants/reportRoot/delegatedAccessReports` | beta | Delegated | Delegated |  |  |
| GET | `/tenantrelationships/managedtenants/reportroot/offboardeduserreports` | beta | Delegated | Delegated |  |  |
| GET | `/tenantrelationships/managedtenants/reportroot/offboardeduserreports/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/tenantrelationships/managedtenants/roleAssignments` | beta | Delegated | Delegated |  |  |
| GET | `/tenantrelationships/managedtenants/roleDefinitions` | beta | Delegated | Delegated |  |  |
| GET | `/tenantRelationships/managedTenants/tenantGroups` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantGroup |
| GET | `/tenantRelationships/managedTenants/tenantGroups/{id}` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantGroup |
| POST | `/tenantRelationships/managedTenants/tenantGroups/tenantSearch` | beta | Delegated | Delegated |  |  |
| GET | `/tenantRelationships/managedTenants/tenants` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenant |
| GET | `/tenantRelationships/managedTenants/tenants/{id}` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenant |
| GET | `/tenantRelationships/managedTenants/tenantsCustomizedInformation` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantCustomizedInformation |
| GET | `/tenantRelationships/managedTenants/tenantsCustomizedInformation/{id}` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantCustomizedInformation |
| GET | `/tenantRelationships/managedTenants/tenantsDetailedInformation` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantDetailedInformation |
| GET | `/tenantRelationships/managedTenants/tenantsDetailedInformation/{id}` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantDetailedInformation |
| GET | `/tenantRelationships/managedTenants/tenantTags` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantTag |
| GET | `/tenantRelationships/managedTenants/tenantTags/{id}` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantTag |
| GET | `/tenantRelationships/managedTenants/tenantUsage` | beta | Delegated | Delegated |  |  |

## Data it exposes

- [auditEvent](https://learn.microsoft.com/graph/api/resources/managedtenants-auditevent?view=graph-rest-1.0)
- [managedTenant](https://learn.microsoft.com/graph/api/resources/managedtenants-managedtenant?view=graph-rest-1.0)
- [managementAction](https://learn.microsoft.com/graph/api/resources/managedtenants-managementaction?view=graph-rest-1.0)
- [managementActionTenantDeploymentStatus](https://learn.microsoft.com/graph/api/resources/managedtenants-managementactiontenantdeploymentstatus?view=graph-rest-1.0)
- [managementIntent](https://learn.microsoft.com/graph/api/resources/managedtenants-managementintent?view=graph-rest-1.0)
- [managementTemplate](https://learn.microsoft.com/graph/api/resources/managedtenants-managementtemplate?view=graph-rest-1.0)
- [myRole](https://learn.microsoft.com/graph/api/resources/managedtenants-myrole?view=graph-rest-1.0)
- [tenant](https://learn.microsoft.com/graph/api/resources/managedtenants-tenant?view=graph-rest-1.0)
- [tenantCustomizedInformation](https://learn.microsoft.com/graph/api/resources/managedtenants-tenantcustomizedinformation?view=graph-rest-1.0)
- [tenantDetailedInformation](https://learn.microsoft.com/graph/api/resources/managedtenants-tenantdetailedinformation?view=graph-rest-1.0)
- [tenantGroup](https://learn.microsoft.com/graph/api/resources/managedtenants-tenantgroup?view=graph-rest-1.0)
- [tenantTag](https://learn.microsoft.com/graph/api/resources/managedtenants-tenanttag?view=graph-rest-1.0)
- [tenantUsage](https://learn.microsoft.com/graph/api/resources/managedtenants-tenantusage?view=graph-rest-1.0)
