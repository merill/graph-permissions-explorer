# Policy.ReadWrite.CrossTenantCapability

> Allows the app to read and write your organization's M365 cross tenant access capabilities on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Policy.ReadWrite.CrossTenantCapability.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read and write your organization's M365 cross tenant access capabilities
- Description: Allows the app to read and write your organization's M365 cross tenant access capabilities without a signed-in user.
- ID: a6325ae7-2b73-4dbd-abed-fbeacfbf8696
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write your organization's M365 cross tenant access capabilities
- Description: Allows the app to read and write your organization's M365 cross tenant access capabilities on behalf of the signed-in user.
- ID: 9ef7463f-1d39-406f-89ea-3483a4645e1c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (78)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/policies/crossTenantAccessPolicy/default/m365Capabilities` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyCrossTenantAccessPolicyDefaultM365Capability, Get-MgBetaPolicyCrossTenantAccessPolicyDefaultM365Capability |
| POST | `/policies/crossTenantAccessPolicy/default/m365Capabilities` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgPolicyCrossTenantAccessPolicyDefaultM365Capability, New-MgBetaPolicyCrossTenantAccessPolicyDefaultM365Capability |
| PATCH | `/policies/crossTenantAccessPolicy/default/m365Capabilities/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPolicyCrossTenantAccessPolicyDefaultM365Capability, Update-MgBetaPolicyCrossTenantAccessPolicyDefaultM365Capability |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/anonymousCalendarSharingFreeBusyDetail` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/default/m365Capabilities/anonymousCalendarSharingFreeBusyDetail` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/anonymousCalendarSharingFreeBusyReviewer` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/default/m365Capabilities/anonymousCalendarSharingFreeBusyReviewer` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/anonymousCalendarSharingFreeBusySimple` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/default/m365Capabilities/anonymousCalendarSharingFreeBusySimple` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantCalendarAvailabilityBasic` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantCalendarAvailabilityBasic` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantCalendarAvailabilityLimitedDetails` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantCalendarAvailabilityLimitedDetails` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantCalendarSharingFreeBusyDetail` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantCalendarSharingFreeBusyDetail` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantCalendarSharingFreeBusyReviewer` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantCalendarSharingFreeBusyReviewer` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantCalendarSharingFreeBusySimple` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantCalendarSharingFreeBusySimple` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantLabelSync` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantLabelSync` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantMailTipsAll` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantMailTipsAll` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantMailTipsLimited` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantMailTipsLimited` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantOpenProfileCard` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantOpenProfileCard` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantPlacesDeskBooking` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantPlacesDeskBooking` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantPlacesRoomBooking` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/default/m365Capabilities/crossTenantPlacesRoomBooking` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crossTenantAccessPolicy/partners/{id}/m365Capabilities` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyCrossTenantAccessPolicyPartnerM365Capability, Get-MgBetaPolicyCrossTenantAccessPolicyPartnerM365Capability |
| POST | `/policies/crossTenantAccessPolicy/partners/{id}/m365Capabilities` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgPolicyCrossTenantAccessPolicyPartnerM365Capability, New-MgBetaPolicyCrossTenantAccessPolicyPartnerM365Capability |
| PATCH | `/policies/crossTenantAccessPolicy/partners/{id}/m365Capabilities/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPolicyCrossTenantAccessPolicyPartnerM365Capability, Update-MgBetaPolicyCrossTenantAccessPolicyPartnerM365Capability |
| DELETE | `/policies/crossTenantAccessPolicy/partners/{id}/m365Capabilities/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgPolicyCrossTenantAccessPolicyPartnerM365Capability, Remove-MgBetaPolicyCrossTenantAccessPolicyPartnerM365Capability |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantCalendarAvailabilityBasic` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantCalendarAvailabilityBasic` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantCalendarAvailabilityBasic` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantCalendarAvailabilityLimitedDetails` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantCalendarAvailabilityLimitedDetails` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantCalendarAvailabilityLimitedDetails` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantCalendarSharingFreeBusyDetail` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantCalendarSharingFreeBusyDetail` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantCalendarSharingFreeBusyDetail` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantCalendarSharingFreeBusyReviewer` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantCalendarSharingFreeBusyReviewer` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantCalendarSharingFreeBusyReviewer` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantCalendarSharingFreeBusySimple` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantCalendarSharingFreeBusySimple` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantCalendarSharingFreeBusySimple` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantGroupDataMigration` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantGroupDataMigration` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantGroupDataMigration` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantLabelSync` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantLabelSync` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantLabelSync` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantMailTipsAll` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantMailTipsAll` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantMailTipsAll` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantMailTipsLimited` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantMailTipsLimited` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantMailTipsLimited` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantMigration` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantMigration` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantMigration` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantOpenProfileCard` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantOpenProfileCard` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantOpenProfileCard` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantPlacesDeskBooking` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantPlacesDeskBooking` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantPlacesDeskBooking` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantPlacesRoomBooking` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantPlacesRoomBooking` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantPlacesRoomBooking` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantUserDataMigration` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantUserDataMigration` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/crosstenantaccesspolicy/partners/{id}/m365Capabilities/crossTenantUserDataMigration` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/policies/crosstenantaccesspolicy/partners/m365CapabilityPartners` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) |  |

## Data it exposes

- [crosstenantaccesspolicy-overview](https://learn.microsoft.com/graph/api/resources/crosstenantaccesspolicy-overview?view=graph-rest-1.0)
- [crossTenantAccessPolicyConfigurationDefault](https://learn.microsoft.com/graph/api/resources/crosstenantaccesspolicyconfigurationdefault?view=graph-rest-1.0)
- [crossTenantAccessPolicyConfigurationPartner](https://learn.microsoft.com/graph/api/resources/crosstenantaccesspolicyconfigurationpartner?view=graph-rest-1.0)
- [crossTenantMailTipsLimited](https://learn.microsoft.com/graph/api/resources/crosstenantmailtipslimited?view=graph-rest-1.0)
- [crossTenantMigration](https://learn.microsoft.com/graph/api/resources/crosstenantmigration?view=graph-rest-1.0)
- [crossTenantOpenProfileCard](https://learn.microsoft.com/graph/api/resources/crosstenantopenprofilecard?view=graph-rest-1.0)
- [crossTenantPlacesRoomBooking](https://learn.microsoft.com/graph/api/resources/crosstenantplacesroombooking?view=graph-rest-1.0)
- [m365-cross-tenant-access-policy-overview](https://learn.microsoft.com/graph/api/resources/m365-cross-tenant-access-policy-overview?view=graph-rest-1.0)
- [m365CapabilityBase](https://learn.microsoft.com/graph/api/resources/m365capabilitybase?view=graph-rest-1.0)
- [m365CapabilityInboundAccess](https://learn.microsoft.com/graph/api/resources/m365capabilityinboundaccess?view=graph-rest-1.0)
