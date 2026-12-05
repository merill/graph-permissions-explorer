# Device.Read.All

> Allows the app to read your organization's devices' configuration information on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Device.Read.All.html
Last changed: 2026-12-05 (4 APIs added)
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read all devices
- Description: Allows the app to read your organization's devices' configuration information without a signed-in user.
- ID: 7438b122-aefc-4978-80ed-43db9fcc7715
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all devices
- Description: Allows the app to read your organization's devices' configuration information on behalf of the signed-in user.
- ID: 951183d1-1a61-466f-a6d1-1fde911bfd95
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (76)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/contacts/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgContactMemberGroup, Confirm-MgBetaContactMemberGroup |
| POST | `/contacts/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgContactMemberObject, Confirm-MgBetaContactMemberObject |
| POST | `/contacts/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgContactMemberGroup, Get-MgBetaContactMemberGroup |
| POST | `/contacts/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgContactMemberObject, Get-MgBetaContactMemberObject |
| GET | `/devices` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDevice, Get-MgBetaDevice |
| GET | `/devices(deviceId='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceByDeviceId, Get-MgBetaDeviceByDeviceId |
| GET | `/devices(deviceId='{id}')/memberOf` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devices(deviceId='{id}')/registeredOwners` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devices(deviceId='{id}')/registeredUsers` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devices(deviceId='{id}')/transitiveMemberOf` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devices(deviceId='{id}')/usageRights` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devices/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDevice, Get-MgBetaDevice |
| POST | `/devices/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgDeviceMemberGroup, Confirm-MgBetaDeviceMemberGroup |
| POST | `/devices/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgDeviceMemberObject, Confirm-MgBetaDeviceMemberObject |
| GET | `/devices/{id}/cloudLicensing/assignments` | v1.0, beta | Application, Delegated |  | Device-CloudLicensing.Read.All (Application), Device-CloudLicensing.Read (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/assignments/{id}` | v1.0, beta | Application, Delegated |  | Device-CloudLicensing.Read.All (Application), Device-CloudLicensing.Read (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/assignments/{id}/allotment` | v1.0, beta | Application, Delegated |  | Device-CloudLicensing.Read.All (Application), Device-CloudLicensing.Read (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/usageRights` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/devices/{id}/cloudLicensing/usageRights/{id}` | v1.0, beta | Application, Delegated |  |  |  |
| GET | `/devices/{id}/cloudLicensing/usageRights/{id}/assignments` | v1.0, beta | Application, Delegated |  | Device-CloudLicensing.Read.All (Application), Device-CloudLicensing.Read (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/waitingMembers` | beta | Application, Delegated |  | Device-CloudLicensing.Read.All (Application), Device-CloudLicensing.Read (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/waitingMembers/{id}` | v1.0, beta | Application, Delegated |  | Device-CloudLicensing.Read.All (Application), Device-CloudLicensing.Read (Delegated) |  |
| GET | `/devices/{id}/cloudLicensing/waitingMembers/{id}/allotment` | v1.0, beta | Application, Delegated |  | Device-CloudLicensing.Read.All (Application), Device-CloudLicensing.Read (Delegated) |  |
| POST | `/devices/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDeviceMemberGroup, Get-MgBetaDeviceMemberGroup |
| POST | `/devices/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDeviceMemberObject, Get-MgBetaDeviceMemberObject |
| GET | `/devices/{id}/memberOf` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceMemberOf, Get-MgBetaDeviceMemberOf |
| GET | `/devices/{id}/organizationalUnitParent` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/devices/{id}/registeredOwners` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceRegisteredOwner, Get-MgBetaDeviceRegisteredOwner |
| GET | `/devices/{id}/registeredUsers` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceRegisteredUser, Get-MgBetaDeviceRegisteredUser |
| GET | `/devices/{id}/transitiveMemberOf` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceTransitiveMemberOf, Get-MgBetaDeviceTransitiveMemberOf |
| GET | `/devices/{id}/usageRights` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaDeviceUsageRights |
| GET | `/devices/delta` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDeviceDelta, Get-MgBetaDeviceDelta |
| GET | `/directory/deletedItems/{id}` | beta | Application, Delegated | Delegated |  | Get-MgBetaDirectoryDeletedItem |
| GET | `/directory/deletedItems/microsoft.graph.administrativeUnit` | beta | Application, Delegated | Delegated |  | Get-MgBetaDirectoryDeletedItemAsAdministrativeUnit |
| GET | `/directory/deletedItems/microsoft.graph.application` | beta | Application, Delegated | Delegated |  | Get-MgBetaDirectoryDeletedItemAsApplication |
| GET | `/directory/deletedItems/microsoft.graph.certificateAuthorityDetail` | beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.certificateBasedAuthPki` | beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.device` | beta | Application, Delegated | Delegated |  | Get-MgBetaDirectoryDeletedItemAsDevice |
| GET | `/directory/deletedItems/microsoft.graph.externalUserProfile` | beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.group` | beta | Application, Delegated | Delegated |  | Get-MgBetaDirectoryDeletedItemAsGroup |
| GET | `/directory/deletedItems/microsoft.graph.pendingExternalUserProfile` | beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.servicePrincipal` | beta | Application, Delegated | Delegated |  | Get-MgBetaDirectoryDeletedItemAsServicePrincipal |
| GET | `/directory/deletedItems/microsoft.graph.user` | beta | Application, Delegated | Delegated |  | Get-MgBetaDirectoryDeletedItemAsUser |
| POST | `/directoryObjects/{id}/checkMemberGroups` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgDirectoryObjectMemberGroup, Confirm-MgBetaDirectoryObjectMemberGroup |
| POST | `/directoryObjects/{id}/checkMemberObjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgDirectoryObjectMemberObject, Confirm-MgBetaDirectoryObjectMemberObject |
| POST | `/directoryObjects/{id}/getMemberGroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgDirectoryObjectMemberGroup, Get-MgBetaDirectoryObjectMemberGroup |
| POST | `/directoryObjects/{id}/getMemberObjects` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryObjectMemberObject, Get-MgBetaDirectoryObjectMemberObject |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.administrativeUnit')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.application')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.appRoleAssignment')orisof('microsoft.graph.user')` | v1.0 | Delegated | Delegated |  | Get-MgDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.device')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.directoryRole')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.group')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.orgContact')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.servicePrincipal')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| GET | `/directoryObjects/delta?$filter=isof('microsoft.graph.user')` | v1.0, beta | Delegated | Delegated |  | Get-MgDirectoryObjectDelta, Get-MgBetaDirectoryObjectDelta |
| PATCH | `/groups/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgGroup, Update-MgBetaGroup |
| POST | `/groups/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Confirm-MgGroupMemberGroup, Confirm-MgBetaGroupMemberGroup |
| POST | `/groups/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Confirm-MgGroupMemberObject, Confirm-MgBetaGroupMemberObject |
| POST | `/groups/{id}/evaluateDynamicMembership` | beta | Delegated | Delegated |  | Test-MgBetaGroupDynamicMembership |
| POST | `/groups/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberGroup, Get-MgBetaGroupMemberGroup |
| POST | `/groups/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | GroupMember.ReadBasic.All (Application) | Get-MgGroupMemberObject, Get-MgBetaGroupMemberObject |
| POST | `/groups/{id}/members/$ref` | v1.0, beta | Delegated | Delegated |  | New-MgGroupMemberByRef, New-MgBetaGroupMemberByRef |
| POST | `/groups/evaluateDynamicMembership` | beta | Delegated | Delegated |  | Test-MgBetaGroupDynamicMembershipRule |
| POST | `/me/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgUserMemberGroup, Confirm-MgBetaUserMemberGroup |
| POST | `/me/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgUserMemberObject, Confirm-MgBetaUserMemberObject |
| POST | `/me/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgUserMemberGroup, Get-MgBetaUserMemberGroup |
| POST | `/me/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |
| POST | `/serviceprincipals/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgServicePrincipalMemberGroup, Confirm-MgBetaServicePrincipalMemberGroup |
| POST | `/serviceprincipals/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgServicePrincipalMemberObject, Confirm-MgBetaServicePrincipalMemberObject |
| POST | `/serviceprincipals/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberGroup, Get-MgBetaServicePrincipalMemberGroup |
| POST | `/serviceprincipals/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgServicePrincipalMemberObject, Get-MgBetaServicePrincipalMemberObject |
| POST | `/users/{id}/checkmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgUserMemberGroup, Confirm-MgBetaUserMemberGroup |
| POST | `/users/{id}/checkmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Confirm-MgUserMemberObject, Confirm-MgBetaUserMemberObject |
| POST | `/users/{id}/getmembergroups` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgUserMemberGroup, Get-MgBetaUserMemberGroup |
| POST | `/users/{id}/getmemberobjects` | v1.0, beta | Application, Delegated |  | Application.Read.All (Application) | Get-MgUserMemberObject, Get-MgBetaUserMemberObject |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [agentIdentityBlueprintPrincipal](https://learn.microsoft.com/graph/api/resources/agentidentityblueprintprincipal?view=graph-rest-1.0)
- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [appRoleAssignment](https://learn.microsoft.com/graph/api/resources/approleassignment?view=graph-rest-1.0)
- [certificateAuthorityDetail](https://learn.microsoft.com/graph/api/resources/certificateauthoritydetail?view=graph-rest-1.0)
- [certificateBasedAuthPki](https://learn.microsoft.com/graph/api/resources/certificatebasedauthpki?view=graph-rest-1.0)
- [waitingMember](https://learn.microsoft.com/graph/api/resources/cloudlicensing-waitingmember?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directory](https://learn.microsoft.com/graph/api/resources/directory?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [directoryRole](https://learn.microsoft.com/graph/api/resources/directoryrole?view=graph-rest-1.0)
- [evaluateDynamicMembershipResult](https://learn.microsoft.com/graph/api/resources/evaluatedynamicmembershipresult?view=graph-rest-1.0)
- [externalUserProfile](https://learn.microsoft.com/graph/api/resources/externaluserprofile?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [groups-overview](https://learn.microsoft.com/graph/api/resources/groups-overview?view=graph-rest-1.0)
- [orgContact](https://learn.microsoft.com/graph/api/resources/orgcontact?view=graph-rest-1.0)
- [pendingExternalUserProfile](https://learn.microsoft.com/graph/api/resources/pendingexternaluserprofile?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [usageRight](https://learn.microsoft.com/graph/api/resources/usageright?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
