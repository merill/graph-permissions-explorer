# DelegatedAdminRelationship.Read.All

> Allows the app to read details of delegated admin relationships with customers like access details (that includes roles) and the duration as well as specific role assignments to security groups on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/DelegatedAdminRelationship.Read.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read Delegated Admin relationships with customers
- Description: Allows the app to read details of delegated admin relationships with customers like access details (that includes roles) and the duration as well as specific role assignments to security groups without a signed-in user.
- ID: f6e9e124-4586-492f-adc0-c6f96e4823fd
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Delegated Admin relationships with customers
- Description: Allows the app to read details of delegated admin relationships with customers like access details (that includes roles) and the duration as well as specific role assignments to security groups on behalf of the signed-in user.
- ID: 0c0064ea-477b-4130-82a5-4c2cc4ff68aa
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (12)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/tenantRelationships/delegatedAdminCustomers` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTenantRelationshipDelegatedAdminCustomer, Get-MgBetaTenantRelationshipDelegatedAdminCustomer |
| GET | `/tenantRelationships/delegatedAdminCustomers/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTenantRelationshipDelegatedAdminCustomer, Get-MgBetaTenantRelationshipDelegatedAdminCustomer |
| GET | `/tenantRelationships/delegatedAdminCustomers/{id}/serviceManagementDetails` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTenantRelationshipDelegatedAdminCustomerServiceManagementDetail, Get-MgBetaTenantRelationshipDelegatedAdminCustomerServiceManagementDetail |
| GET | `/tenantrelationships/delegatedadmincustomers/filterbycurrentuser` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/tenantRelationships/delegatedAdminRelationships` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTenantRelationshipDelegatedAdminRelationship, Get-MgBetaTenantRelationshipDelegatedAdminRelationship |
| GET | `/tenantRelationships/delegatedAdminRelationships/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTenantRelationshipDelegatedAdminRelationship, Get-MgBetaTenantRelationshipDelegatedAdminRelationship |
| GET | `/tenantRelationships/delegatedAdminRelationships/{id}/accessAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTenantRelationshipDelegatedAdminRelationshipAccessAssignment, Get-MgBetaTenantRelationshipDelegatedAdminRelationshipAccessAssignment |
| GET | `/tenantRelationships/delegatedAdminRelationships/{id}/accessAssignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTenantRelationshipDelegatedAdminRelationshipAccessAssignment, Get-MgBetaTenantRelationshipDelegatedAdminRelationshipAccessAssignment |
| GET | `/tenantRelationships/delegatedAdminRelationships/{id}/operations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTenantRelationshipDelegatedAdminRelationshipOperation, Get-MgBetaTenantRelationshipDelegatedAdminRelationshipOperation |
| GET | `/tenantRelationships/delegatedAdminRelationships/{id}/operations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTenantRelationshipDelegatedAdminRelationshipOperation, Get-MgBetaTenantRelationshipDelegatedAdminRelationshipOperation |
| GET | `/tenantRelationships/delegatedAdminRelationships/{id}/requests` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTenantRelationshipDelegatedAdminRelationshipRequest, Get-MgBetaTenantRelationshipDelegatedAdminRelationshipRequest |
| GET | `/tenantRelationships/delegatedAdminRelationships/{id}/requests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgTenantRelationshipDelegatedAdminRelationshipRequest, Get-MgBetaTenantRelationshipDelegatedAdminRelationshipRequest |

## Data it exposes

- [delegatedAdminAccessAssignment](https://learn.microsoft.com/graph/api/resources/delegatedadminaccessassignment?view=graph-rest-1.0)
- [delegatedAdminCustomer](https://learn.microsoft.com/graph/api/resources/delegatedadmincustomer?view=graph-rest-1.0)
- [delegatedAdminRelationship](https://learn.microsoft.com/graph/api/resources/delegatedadminrelationship?view=graph-rest-1.0)
- [delegatedAdminRelationshipOperation](https://learn.microsoft.com/graph/api/resources/delegatedadminrelationshipoperation?view=graph-rest-1.0)
- [delegatedAdminRelationshipRequest](https://learn.microsoft.com/graph/api/resources/delegatedadminrelationshiprequest?view=graph-rest-1.0)
- [delegatedAdminServiceManagementDetail](https://learn.microsoft.com/graph/api/resources/delegatedadminservicemanagementdetail?view=graph-rest-1.0)
- [resellerDelegatedAdminRelationship](https://learn.microsoft.com/graph/api/resources/resellerdelegatedadminrelationship?view=graph-rest-1.0)
