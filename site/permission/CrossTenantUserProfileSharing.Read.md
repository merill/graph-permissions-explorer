# CrossTenantUserProfileSharing.Read

> Allows the application to list and query user profile information associated with the current tenant on behalf of the signed-in user.  It also permits the application to export external user data (e.g. customer content or system-generated logs), associated with the current tenant on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CrossTenantUserProfileSharing.Read.html
Data checked: 2026-12-08

## Permission types


### Delegated

- Display name: Read shared cross-tenant user profile and export data
- Description: Allows the application to list and query user profile information associated with the current tenant on behalf of the signed-in user.  It also permits the application to export external user data (e.g. customer content or system-generated logs), associated with the current tenant on behalf of the signed-in user.
- ID: cb1ba48f-d22b-4325-a07f-74135a62ee41
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/inboundSharedUserProfiles/{id}` | beta | Delegated | Delegated |  | Get-MgBetaDirectoryInboundSharedUserProfile |
| GET | `/directory/outboundSharedUserProfiles` | beta | Delegated | Delegated |  | Get-MgBetaDirectoryOutboundSharedUserProfile |
| GET | `/directory/outboundSharedUserProfiles/{id}` | beta | Delegated | Delegated |  | Get-MgBetaDirectoryOutboundSharedUserProfile |
| GET | `/directory/outboundSharedUserProfiles/{id}/tenants` | beta | Delegated | Delegated |  | Get-MgBetaDirectoryOutboundSharedUserProfileTenant |

## Data it exposes

- [inboundSharedUserProfile](https://learn.microsoft.com/graph/api/resources/inboundshareduserprofile?view=graph-rest-1.0)
- [outboundSharedUserProfile](https://learn.microsoft.com/graph/api/resources/outboundshareduserprofile?view=graph-rest-1.0)
- [tenantReference](https://learn.microsoft.com/graph/api/resources/tenantreference?view=graph-rest-1.0)
