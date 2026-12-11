# ManagedTenants.ReadWrite.All

> Allows the app to read and write all managed tenant information on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ManagedTenants.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types


### Delegated

- Display name: Read and write all managed tenant information
- Description: Allows the app to read and write all managed tenant information on behalf of the signed-in user.
- ID: b31fa710-c9b3-4d9e-8f5e-8036eecddab9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (58)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/managedtenant/auditevents` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) |  |
| GET | `/tenantRelationships/managedTenants/auditEvents/{id}` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantAuditEvent |
| GET | `/tenantRelationships/managedTenants/managementActions` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantManagementAction |
| GET | `/tenantRelationships/managedTenants/managementActions/{id}` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantManagementAction |
| POST | `/tenantRelationships/managedTenants/managementActions/{id}/apply` | beta | Delegated | Delegated |  |  |
| GET | `/tenantRelationships/managedTenants/managementActionTenantDeploymentStatuses` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantManagementActionTenantDeploymentStatus |
| GET | `/tenantRelationships/managedTenants/managementActionTenantDeploymentStatuses/{id}` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantManagementActionTenantDeploymentStatus |
| POST | `/tenantRelationships/managedTenants/managementActionTenantDeploymentStatuses/changeDeploymentStatus` | beta | Delegated | Delegated |  |  |
| GET | `/tenantRelationships/managedTenants/managementIntents` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantManagementIntent |
| GET | `/tenantRelationships/managedTenants/managementIntents/{id}` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantManagementIntent |
| GET | `/tenantRelationships/managedTenants/managementTemplates` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantManagementTemplate |
| GET | `/tenantRelationships/managedTenants/managementTemplates/{id}` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantManagementTemplate |
| GET | `/tenantRelationships/managedTenants/myRoles` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantMyRole |
| GET | `/tenantrelationships/managedtenants/procedures` | beta | Delegated | Delegated |  |  |
| POST | `/tenantrelationships/managedtenants/procedures` | beta | Delegated | Delegated |  |  |
| GET | `/tenantrelationships/managedtenants/procedures/{id}` | beta | Delegated | Delegated |  |  |
| PUT | `/tenantrelationships/managedtenants/procedures/{id}` | beta | Delegated | Delegated |  |  |
| PATCH | `/tenantrelationships/managedtenants/procedures/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/tenantrelationships/managedtenants/procedures/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/tenantrelationships/managedtenants/procedures/{id}/run` | beta | Delegated | Delegated |  |  |
| GET | `/tenantrelationships/managedtenants/procedurestepdefinitions` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) |  |
| GET | `/tenantrelationships/managedtenants/procedurestepdefinitions/{id}` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) |  |
| GET | `/tenantrelationships/managedtenants/recordroot/offboardeduserrecords` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) |  |
| GET | `/tenantrelationships/managedtenants/recordroot/offboardeduserrecords/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/tenantrelationships/managedtenants/recordroot/offboardeduserrecords/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/tenantrelationships/managedtenants/recordroot/offboardeduserrecords/{id}/completeoffboarding` | beta | Delegated | Delegated |  |  |
| GET | `/tenantrelationships/managedtenants/recordRoot/supportOrganizationRecords` | beta | Delegated | Delegated |  |  |
| POST | `/tenantrelationships/managedtenants/recordRoot/supportOrganizationRecords` | beta | Delegated | Delegated |  |  |
| PUT | `/tenantrelationships/managedtenants/recordRoot/supportOrganizationRecords` | beta | Delegated | Delegated |  |  |
| PATCH | `/tenantrelationships/managedtenants/recordRoot/supportOrganizationRecords` | beta | Delegated | Delegated |  |  |
| DELETE | `/tenantrelationships/managedtenants/recordRoot/supportOrganizationRecords` | beta | Delegated | Delegated |  |  |
| GET | `/tenantrelationships/managedtenants/recordRoot/supportOrganizationRecords/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/tenantrelationships/managedtenants/recordRoot/supportOrganizationRecords/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/tenantrelationships/managedtenants/reportroot/offboardeduserreports` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) |  |
| GET | `/tenantrelationships/managedtenants/reportroot/offboardeduserreports/{id}` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) |  |
| GET | `/tenantrelationships/managedtenants/roleAssignments` | beta | Delegated | Delegated |  |  |
| POST | `/tenantrelationships/managedtenants/roleAssignments` | beta | Delegated | Delegated |  |  |
| GET | `/tenantrelationships/managedtenants/roleDefinitions` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) |  |
| GET | `/tenantRelationships/managedTenants/tenantGroups` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantGroup |
| GET | `/tenantRelationships/managedTenants/tenantGroups/{id}` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantGroup |
| POST | `/tenantRelationships/managedTenants/tenantGroups/tenantSearch` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) |  |
| GET | `/tenantRelationships/managedTenants/tenants` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenant |
| GET | `/tenantRelationships/managedTenants/tenants/{id}` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenant |
| POST | `/tenantRelationships/managedTenants/tenants/{id}/offboardTenant` | beta | Delegated | Delegated |  |  |
| POST | `/tenantRelationships/managedTenants/tenants/{id}/resetTenantOnboardingStatus` | beta | Delegated | Delegated |  |  |
| GET | `/tenantRelationships/managedTenants/tenantsCustomizedInformation` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantCustomizedInformation |
| GET | `/tenantRelationships/managedTenants/tenantsCustomizedInformation/{id}` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantCustomizedInformation |
| PATCH | `/tenantRelationships/managedTenants/tenantsCustomizedInformation/{id}` | beta | Delegated | Delegated |  | Update-MgBetaTenantRelationshipManagedTenantCustomizedInformation |
| GET | `/tenantRelationships/managedTenants/tenantsDetailedInformation` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantDetailedInformation |
| GET | `/tenantRelationships/managedTenants/tenantsDetailedInformation/{id}` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) | Get-MgBetaTenantRelationshipManagedTenantDetailedInformation |
| GET | `/tenantRelationships/managedTenants/tenantTags` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantTag |
| POST | `/tenantRelationships/managedTenants/tenantTags` | beta | Delegated | Delegated |  | New-MgBetaTenantRelationshipManagedTenantTag |
| GET | `/tenantRelationships/managedTenants/tenantTags/{id}` | beta | Delegated | Delegated |  | Get-MgBetaTenantRelationshipManagedTenantTag |
| PATCH | `/tenantRelationships/managedTenants/tenantTags/{id}` | beta | Delegated | Delegated |  | Update-MgBetaTenantRelationshipManagedTenantTag |
| DELETE | `/tenantRelationships/managedTenants/tenantTags/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaTenantRelationshipManagedTenantTag |
| POST | `/tenantRelationships/managedTenants/tenantTags/{id}/assignTag` | beta | Delegated | Delegated |  |  |
| POST | `/tenantRelationships/managedTenants/tenantTags/{id}/unassignTag` | beta | Delegated | Delegated |  |  |
| GET | `/tenantRelationships/managedTenants/tenantUsage` | beta | Delegated |  | ManagedTenants.Read.All (Delegated) |  |

## Data it exposes

- [auditEvent](https://learn.microsoft.com/graph/api/resources/managedtenants-auditevent?view=graph-rest-1.0)
- [managedTenant](https://learn.microsoft.com/graph/api/resources/managedtenants-managedtenant?view=graph-rest-1.0)
- [managementAction](https://learn.microsoft.com/graph/api/resources/managedtenants-managementaction?view=graph-rest-1.0)
- [managementActionDeploymentStatus](https://learn.microsoft.com/graph/api/resources/managedtenants-managementactiondeploymentstatus?view=graph-rest-1.0)
- [managementActionTenantDeploymentStatus](https://learn.microsoft.com/graph/api/resources/managedtenants-managementactiontenantdeploymentstatus?view=graph-rest-1.0)
- [managementIntent](https://learn.microsoft.com/graph/api/resources/managedtenants-managementintent?view=graph-rest-1.0)
- [managementTemplate](https://learn.microsoft.com/graph/api/resources/managedtenants-managementtemplate?view=graph-rest-1.0)
- [myRole](https://learn.microsoft.com/graph/api/resources/managedtenants-myrole?view=graph-rest-1.0)
- [tenant](https://learn.microsoft.com/graph/api/resources/managedtenants-tenant?view=graph-rest-1.0)
- [tenantContactInformation](https://learn.microsoft.com/graph/api/resources/managedtenants-tenantcontactinformation?view=graph-rest-1.0)
- [tenantCustomizedInformation](https://learn.microsoft.com/graph/api/resources/managedtenants-tenantcustomizedinformation?view=graph-rest-1.0)
- [tenantDetailedInformation](https://learn.microsoft.com/graph/api/resources/managedtenants-tenantdetailedinformation?view=graph-rest-1.0)
- [tenantGroup](https://learn.microsoft.com/graph/api/resources/managedtenants-tenantgroup?view=graph-rest-1.0)
- [tenantInfo](https://learn.microsoft.com/graph/api/resources/managedtenants-tenantinfo?view=graph-rest-1.0)
- [tenantTag](https://learn.microsoft.com/graph/api/resources/managedtenants-tenanttag?view=graph-rest-1.0)
- [tenantUsage](https://learn.microsoft.com/graph/api/resources/managedtenants-tenantusage?view=graph-rest-1.0)
