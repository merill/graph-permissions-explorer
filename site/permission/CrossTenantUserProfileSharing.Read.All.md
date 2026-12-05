# CrossTenantUserProfileSharing.Read.All

> Allows the application to list and query any shared user profile information associated with the current tenant on behalf of the signed-in user.  It also permits the application to export external user data (e.g. customer content or system-generated logs), for any user associated with the current tenant on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CrossTenantUserProfileSharing.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read all shared cross-tenant user profiles and export their data
- Description: Allows the application to list and query any shared user profile information associated with the current tenant without a signed-in user.  It also permits the application to export external user data (e.g. customer content or system-generated logs), for any user associated with the current tenant without a signed-in user.
- ID: 8b919d44-6192-4f3d-8a3b-f86f8069ae3c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all shared cross-tenant user profiles and export their data
- Description: Allows the application to list and query any shared user profile information associated with the current tenant on behalf of the signed-in user.  It also permits the application to export external user data (e.g. customer content or system-generated logs), for any user associated with the current tenant on behalf of the signed-in user.
- ID: 759dcd16-3c90-463c-937e-abf89f991c18
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/inboundSharedUserProfiles` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDirectoryInboundSharedUserProfile |
| GET | `/directory/inboundSharedUserProfiles/{id}` | beta | Application, Delegated | Application | CrossTenantUserProfileSharing.Read (Delegated) | Get-MgBetaDirectoryInboundSharedUserProfile |
| POST | `/directory/inboundSharedUserProfiles/{id}/exportPersonalData` | beta | Application, Delegated | Application, Delegated |  | Export-MgBetaDirectoryInboundSharedUserProfilePersonalData |
| GET | `/directory/outboundSharedUserProfiles` | beta | Application, Delegated | Application | CrossTenantUserProfileSharing.Read (Delegated) | Get-MgBetaDirectoryOutboundSharedUserProfile |
| GET | `/directory/outboundSharedUserProfiles/{id}` | beta | Application, Delegated | Application | CrossTenantUserProfileSharing.Read (Delegated) | Get-MgBetaDirectoryOutboundSharedUserProfile |
| GET | `/directory/outboundSharedUserProfiles/{id}/tenants` | beta | Application, Delegated | Application | CrossTenantUserProfileSharing.Read (Delegated) | Get-MgBetaDirectoryOutboundSharedUserProfileTenant |

## Data it exposes

- [inboundSharedUserProfile](https://learn.microsoft.com/graph/api/resources/inboundshareduserprofile?view=graph-rest-1.0)
- [outboundSharedUserProfile](https://learn.microsoft.com/graph/api/resources/outboundshareduserprofile?view=graph-rest-1.0)
- [tenantReference](https://learn.microsoft.com/graph/api/resources/tenantreference?view=graph-rest-1.0)
