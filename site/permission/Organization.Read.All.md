# Organization.Read.All

> Allows the app to read the organization and related resources, on behalf of the signed-in user. Related resources include things like subscribed skus and tenant branding information.

Source: https://graphpermissions.merill.net/permission/Organization.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read organization information
- Description: Allows the app to read the organization and related resources, without a signed-in user. Related resources include things like subscribed skus and tenant branding information.
- ID: 498476ce-e0fe-48b0-b801-37ba7e2685c6
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read organization information
- Description: Allows the app to read the organization and related resources, on behalf of the signed-in user. Related resources include things like subscribed skus and tenant branding information.
- ID: 4908d5b9-3fb2-4b1e-9336-1888b7937185
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (32)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/administrativeUnits/{id}/extensions/{id}` | beta | Application |  |  | Get-MgBetaAdministrativeUnitExtension |
| GET | `/devices/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgBetaDeviceExtension, Get-MgDeviceExtension |
| GET | `/directory/subscriptions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectorySubscription, Get-MgBetaDirectorySubscription |
| GET | `/directory/subscriptions(commerceSubscriptionId='{id}')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectorySubscriptionByCommerceSubscriptionId, Get-MgBetaDirectorySubscriptionByCommerceSubscriptionId, Get-MgBetaDirectorySubscriptionByOcpSubscriptionId |
| GET | `/directory/subscriptions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectorySubscription, Get-MgBetaDirectorySubscription |
| GET | `/drive/items/{id}/extensions/{id}` | beta | Application |  |  |  |
| GET | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgBetaGroupEventExtension, Get-MgGroupEventExtension |
| GET | `/groups/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgBetaGroupExtension, Get-MgGroupExtension |
| GET | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgBetaGroupThreadPostExtension, Get-MgGroupThreadPostExtension |
| GET | `/organization` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgOrganization, Get-MgBetaOrganization |
| GET | `/organization/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgOrganization, Get-MgBetaOrganization |
| GET | `/organization/{id}/branding` | v1.0, beta | Application, Delegated |  | OrganizationalBranding.Read.All (Application), User.Read (Delegated) | Get-MgOrganizationBranding, Get-MgBetaOrganizationBranding |
| GET | `/organization/{id}/branding/localizations` | v1.0, beta | Application, Delegated |  | OrganizationalBranding.Read.All (Application), User.Read (Delegated) | Get-MgOrganizationBrandingLocalization, Get-MgBetaOrganizationBrandingLocalization |
| GET | `/organization/{id}/branding/localizations/{id}` | v1.0, beta | Application, Delegated |  | OrganizationalBranding.Read.All (Application), User.Read (Delegated) | Get-MgOrganizationBrandingLocalization, Get-MgBetaOrganizationBrandingLocalization |
| GET | `/organization/{id}/branding/localizations/{id}/{id}` | v1.0, beta | Application, Delegated |  | OrganizationalBranding.Read.All (Application) |  |
| GET | `/organization/{id}/certificateBasedAuthConfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgOrganizationCertificateBasedAuthConfiguration, Get-MgBetaOrganizationCertificateBasedAuthConfiguration |
| GET | `/organization/{id}/certificateBasedAuthConfiguration/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgOrganizationCertificateBasedAuthConfiguration, Get-MgBetaOrganizationCertificateBasedAuthConfiguration |
| GET | `/organization/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgOrganizationExtension, Get-MgBetaOrganizationExtension |
| GET | `/organization/{id}/settings/contactInsights` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaOrganizationSettingContactInsight |
| GET | `/organization/{id}/settings/microsoftApplicationDataAccess` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaOrganizationSettingMicrosoftApplicationDataAccess |
| GET | `/sites/{id}/extensions/{id}` | beta | Application |  |  |  |
| GET | `/subscribedSkus` | v1.0, beta | Application, Delegated |  | LicenseAssignment.Read.All (Application) | Get-MgSubscribedSku, Get-MgBetaSubscribedSku |
| GET | `/subscribedSkus/{id}` | v1.0, beta | Application, Delegated |  | LicenseAssignment.Read.All (Application) | Get-MgSubscribedSku, Get-MgBetaSubscribedSku |
| GET | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgUserContactExtension, Get-MgBetaUserContactExtension |
| GET | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgBetaUserEventExtension, Get-MgUserEventExtension |
| GET | `/users/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgUserExtension, Get-MgBetaUserExtension |
| GET | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgUserMessageExtension, Get-MgBetaUserMessageExtension |
| GET | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Application |  |  |  |
| GET | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Application |  |  |  |
| GET | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Application |  |  |  |
| GET | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgUserTodoListExtension, Get-MgBetaUserTodoListExtension |
| GET | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Application |  |  | Get-MgUserTodoTaskExtension, Get-MgBetaUserTodoTaskExtension |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [basetasklist](https://learn.microsoft.com/graph/api/resources/basetasklist?view=graph-rest-1.0)
- [companySubscription](https://learn.microsoft.com/graph/api/resources/companysubscription?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [driveItem](https://learn.microsoft.com/graph/api/resources/driveitem?view=graph-rest-1.0)
- [event](https://learn.microsoft.com/graph/api/resources/event?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [insightsSettings](https://learn.microsoft.com/graph/api/resources/insightssettings?view=graph-rest-1.0)
- [message](https://learn.microsoft.com/graph/api/resources/message?view=graph-rest-1.0)
- [microsoftApplicationDataAccessSettings](https://learn.microsoft.com/graph/api/resources/microsoftapplicationdataaccesssettings?view=graph-rest-1.0)
- [note](https://learn.microsoft.com/graph/api/resources/note?view=graph-rest-1.0)
- [opentypeextension](https://learn.microsoft.com/graph/api/resources/opentypeextension?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [organizationalBranding](https://learn.microsoft.com/graph/api/resources/organizationalbranding?view=graph-rest-1.0)
- [organizationalBrandingLocalization](https://learn.microsoft.com/graph/api/resources/organizationalbrandinglocalization?view=graph-rest-1.0)
- [post](https://learn.microsoft.com/graph/api/resources/post?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [subscribedSku](https://learn.microsoft.com/graph/api/resources/subscribedsku?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
