# DelegatedAdminRelationship.ReadWrite.All

> Allows the app to manage (create-update-terminate) Delegated Admin relationships with customers as well as role assignments to security groups for active Delegated Admin relationships on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/DelegatedAdminRelationship.ReadWrite.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Manage Delegated Admin relationships with customers
- Description: Allows the app to manage (create-update-terminate) Delegated Admin relationships with customers and role assignments to security groups for active Delegated Admin relationships without a signed-in user.
- ID: cc13eba4-8cd8-44c6-b4d4-f93237adce58
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Manage Delegated Admin relationships with customers
- Description: Allows the app to manage (create-update-terminate) Delegated Admin relationships with customers as well as role assignments to security groups for active Delegated Admin relationships on behalf of the signed-in user.
- ID: 885f682f-a990-4bad-a642-36736a74b0c7
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (19)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/tenantRelationships/delegatedAdminCustomers` | v1.0, beta | Application, Delegated |  | DelegatedAdminRelationship.Read.All (Application) | Get-MgTenantRelationshipDelegatedAdminCustomer, Get-MgBetaTenantRelationshipDelegatedAdminCustomer |
| GET | `/tenantRelationships/delegatedAdminCustomers/{id}` | v1.0, beta | Application, Delegated |  | DelegatedAdminRelationship.Read.All (Application) | Get-MgTenantRelationshipDelegatedAdminCustomer, Get-MgBetaTenantRelationshipDelegatedAdminCustomer |
| GET | `/tenantRelationships/delegatedAdminCustomers/{id}/serviceManagementDetails` | v1.0, beta | Application, Delegated |  | DelegatedAdminRelationship.Read.All (Application) | Get-MgTenantRelationshipDelegatedAdminCustomerServiceManagementDetail, Get-MgBetaTenantRelationshipDelegatedAdminCustomerServiceManagementDetail |
| GET | `/tenantrelationships/delegatedadmincustomers/filterbycurrentuser` | v1.0, beta | Delegated |  | DelegatedAdminRelationship.Read.All (Delegated) |  |
| GET | `/tenantRelationships/delegatedAdminRelationships` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTenantRelationshipDelegatedAdminRelationship, Get-MgBetaTenantRelationshipDelegatedAdminRelationship |
| POST | `/tenantRelationships/delegatedAdminRelationships` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgTenantRelationshipDelegatedAdminRelationship, New-MgBetaTenantRelationshipDelegatedAdminRelationship |
| GET | `/tenantRelationships/delegatedAdminRelationships/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTenantRelationshipDelegatedAdminRelationship, Get-MgBetaTenantRelationshipDelegatedAdminRelationship |
| PATCH | `/tenantRelationships/delegatedAdminRelationships/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgTenantRelationshipDelegatedAdminRelationship, Update-MgBetaTenantRelationshipDelegatedAdminRelationship |
| DELETE | `/tenantRelationships/delegatedAdminRelationships/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgTenantRelationshipDelegatedAdminRelationship, Remove-MgBetaTenantRelationshipDelegatedAdminRelationship |
| GET | `/tenantRelationships/delegatedAdminRelationships/{id}/accessAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTenantRelationshipDelegatedAdminRelationshipAccessAssignment, Get-MgBetaTenantRelationshipDelegatedAdminRelationshipAccessAssignment |
| POST | `/tenantRelationships/delegatedAdminRelationships/{id}/accessAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgTenantRelationshipDelegatedAdminRelationshipAccessAssignment, New-MgBetaTenantRelationshipDelegatedAdminRelationshipAccessAssignment |
| GET | `/tenantRelationships/delegatedAdminRelationships/{id}/accessAssignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTenantRelationshipDelegatedAdminRelationshipAccessAssignment, Get-MgBetaTenantRelationshipDelegatedAdminRelationshipAccessAssignment |
| PATCH | `/tenantRelationships/delegatedAdminRelationships/{id}/accessAssignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgTenantRelationshipDelegatedAdminRelationshipAccessAssignment, Update-MgBetaTenantRelationshipDelegatedAdminRelationshipAccessAssignment |
| DELETE | `/tenantRelationships/delegatedAdminRelationships/{id}/accessAssignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgTenantRelationshipDelegatedAdminRelationshipAccessAssignment, Remove-MgBetaTenantRelationshipDelegatedAdminRelationshipAccessAssignment |
| GET | `/tenantRelationships/delegatedAdminRelationships/{id}/operations` | v1.0, beta | Application, Delegated |  | DelegatedAdminRelationship.Read.All (Application) | Get-MgTenantRelationshipDelegatedAdminRelationshipOperation, Get-MgBetaTenantRelationshipDelegatedAdminRelationshipOperation |
| GET | `/tenantRelationships/delegatedAdminRelationships/{id}/operations/{id}` | v1.0, beta | Application, Delegated |  | DelegatedAdminRelationship.Read.All (Application) | Get-MgTenantRelationshipDelegatedAdminRelationshipOperation, Get-MgBetaTenantRelationshipDelegatedAdminRelationshipOperation |
| GET | `/tenantRelationships/delegatedAdminRelationships/{id}/requests` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTenantRelationshipDelegatedAdminRelationshipRequest, Get-MgBetaTenantRelationshipDelegatedAdminRelationshipRequest |
| POST | `/tenantRelationships/delegatedAdminRelationships/{id}/requests` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgTenantRelationshipDelegatedAdminRelationshipRequest, New-MgBetaTenantRelationshipDelegatedAdminRelationshipRequest |
| GET | `/tenantRelationships/delegatedAdminRelationships/{id}/requests/{id}` | v1.0, beta | Application, Delegated |  | DelegatedAdminRelationship.Read.All (Application) | Get-MgTenantRelationshipDelegatedAdminRelationshipRequest, Get-MgBetaTenantRelationshipDelegatedAdminRelationshipRequest |

## Data it exposes

- [delegatedAdminAccessAssignment](https://learn.microsoft.com/graph/api/resources/delegatedadminaccessassignment?view=graph-rest-1.0)
- [delegatedAdminAccessContainer](https://learn.microsoft.com/graph/api/resources/delegatedadminaccesscontainer?view=graph-rest-1.0)
- [delegatedAdminAccessDetails](https://learn.microsoft.com/graph/api/resources/delegatedadminaccessdetails?view=graph-rest-1.0)
- [delegatedAdminCustomer](https://learn.microsoft.com/graph/api/resources/delegatedadmincustomer?view=graph-rest-1.0)
- [delegatedAdminRelationship](https://learn.microsoft.com/graph/api/resources/delegatedadminrelationship?view=graph-rest-1.0)
- [delegatedAdminRelationshipCustomerParticipant](https://learn.microsoft.com/graph/api/resources/delegatedadminrelationshipcustomerparticipant?view=graph-rest-1.0)
- [delegatedAdminRelationshipOperation](https://learn.microsoft.com/graph/api/resources/delegatedadminrelationshipoperation?view=graph-rest-1.0)
- [delegatedAdminRelationshipRequest](https://learn.microsoft.com/graph/api/resources/delegatedadminrelationshiprequest?view=graph-rest-1.0)
- [delegatedAdminServiceManagementDetail](https://learn.microsoft.com/graph/api/resources/delegatedadminservicemanagementdetail?view=graph-rest-1.0)
- [resellerDelegatedAdminRelationship](https://learn.microsoft.com/graph/api/resources/resellerdelegatedadminrelationship?view=graph-rest-1.0)
