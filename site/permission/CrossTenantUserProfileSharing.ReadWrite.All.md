# CrossTenantUserProfileSharing.ReadWrite.All

> Allows the application to list and query any shared user profile information associated with the current tenant on behalf of the signed-in user.  It also permits the application to export and remove external user data (e.g. customer content or system-generated logs), for any user associated with the current tenant on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CrossTenantUserProfileSharing.ReadWrite.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read all shared cross-tenant user profiles and export or delete their data
- Description: Allows the application to list and query any shared user profile information associated with the current tenant without a signed-in user.  It also permits the application to export and remove external user data (e.g. customer content or system-generated logs), for any user associated with the current tenant without a signed-in user.
- ID: 306785c5-c09b-4ba0-a4ee-023f3da165cb
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all shared cross-tenant user profiles and export or delete their data
- Description: Allows the application to list and query any shared user profile information associated with the current tenant on behalf of the signed-in user.  It also permits the application to export and remove external user data (e.g. customer content or system-generated logs), for any user associated with the current tenant on behalf of the signed-in user.
- ID: 64dfa325-cbf8-48e3-938d-51224a0cac01
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/inboundSharedUserProfiles` | beta | Application, Delegated |  | CrossTenantUserProfileSharing.Read.All (Application) | Get-MgBetaDirectoryInboundSharedUserProfile |
| GET | `/directory/inboundSharedUserProfiles/{id}` | beta | Application, Delegated |  | CrossTenantUserProfileSharing.Read.All (Application), CrossTenantUserProfileSharing.Read (Delegated) | Get-MgBetaDirectoryInboundSharedUserProfile |
| POST | `/directory/inboundSharedUserProfiles/{id}/exportPersonalData` | beta | Application, Delegated |  | CrossTenantUserProfileSharing.Read.All (Application) | Export-MgBetaDirectoryInboundSharedUserProfilePersonalData |
| POST | `/directory/inboundSharedUserProfiles/{id}/removePersonalData` | beta | Application, Delegated | Application | CrossTenantUserProfileSharing.ReadWrite (Delegated) | Remove-MgBetaDirectoryInboundSharedUserProfilePersonalData |
| GET | `/directory/outboundSharedUserProfiles` | beta | Application, Delegated |  | CrossTenantUserProfileSharing.Read.All (Application), CrossTenantUserProfileSharing.Read (Delegated) | Get-MgBetaDirectoryOutboundSharedUserProfile |
| GET | `/directory/outboundSharedUserProfiles/{id}` | beta | Application, Delegated |  | CrossTenantUserProfileSharing.Read.All (Application), CrossTenantUserProfileSharing.Read (Delegated) | Get-MgBetaDirectoryOutboundSharedUserProfile |
| GET | `/directory/outboundSharedUserProfiles/{id}/tenants` | beta | Application, Delegated |  | CrossTenantUserProfileSharing.Read.All (Application), CrossTenantUserProfileSharing.Read (Delegated) | Get-MgBetaDirectoryOutboundSharedUserProfileTenant |
| POST | `/directory/outboundSharedUserProfiles/{id}/tenants/{id}/removePersonalData` | beta | Application, Delegated | Application | CrossTenantUserProfileSharing.ReadWrite (Delegated) | Remove-MgBetaDirectoryOutboundSharedUserProfileTenantPersonalData |

## Data it exposes

- [inboundSharedUserProfile](https://learn.microsoft.com/graph/api/resources/inboundshareduserprofile?view=graph-rest-1.0)
- [outboundSharedUserProfile](https://learn.microsoft.com/graph/api/resources/outboundshareduserprofile?view=graph-rest-1.0)
- [tenantReference](https://learn.microsoft.com/graph/api/resources/tenantreference?view=graph-rest-1.0)
