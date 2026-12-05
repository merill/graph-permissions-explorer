# CrossTenantUserProfileSharing.ReadWrite

> Allows the application to list and query user profile information associated with the current tenant on behalf of the signed-in user.  It also permits the application to export and remove external user data (e.g. customer content or system-generated logs), associated with the current tenant on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CrossTenantUserProfileSharing.ReadWrite.html
Data checked: 2026-12-05

## Permission types


### Delegated

- Display name: Read shared cross-tenant user profile and export or delete data
- Description: Allows the application to list and query user profile information associated with the current tenant on behalf of the signed-in user.  It also permits the application to export and remove external user data (e.g. customer content or system-generated logs), associated with the current tenant on behalf of the signed-in user.
- ID: eed0129d-dc60-4f30-8641-daf337a39ffd
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/inboundSharedUserProfiles/{id}` | beta | Delegated |  | CrossTenantUserProfileSharing.Read (Delegated) | Get-MgBetaDirectoryInboundSharedUserProfile |
| POST | `/directory/inboundSharedUserProfiles/{id}/removePersonalData` | beta | Delegated | Delegated |  | Remove-MgBetaDirectoryInboundSharedUserProfilePersonalData |
| GET | `/directory/outboundSharedUserProfiles` | beta | Delegated |  | CrossTenantUserProfileSharing.Read (Delegated) | Get-MgBetaDirectoryOutboundSharedUserProfile |
| GET | `/directory/outboundSharedUserProfiles/{id}` | beta | Delegated |  | CrossTenantUserProfileSharing.Read (Delegated) | Get-MgBetaDirectoryOutboundSharedUserProfile |
| GET | `/directory/outboundSharedUserProfiles/{id}/tenants` | beta | Delegated |  | CrossTenantUserProfileSharing.Read (Delegated) | Get-MgBetaDirectoryOutboundSharedUserProfileTenant |
| POST | `/directory/outboundSharedUserProfiles/{id}/tenants/{id}/removePersonalData` | beta | Delegated | Delegated |  | Remove-MgBetaDirectoryOutboundSharedUserProfileTenantPersonalData |

## Data it exposes

- [inboundSharedUserProfile](https://learn.microsoft.com/graph/api/resources/inboundshareduserprofile?view=graph-rest-1.0)
- [outboundSharedUserProfile](https://learn.microsoft.com/graph/api/resources/outboundshareduserprofile?view=graph-rest-1.0)
- [tenantReference](https://learn.microsoft.com/graph/api/resources/tenantreference?view=graph-rest-1.0)
