# Organization.ReadWrite.All

> Allows the app to read and write the organization and related resources, on behalf of the signed-in user. Related resources include things like subscribed skus and tenant branding information.

Source: https://graphpermissions.merill.net/permission/Organization.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write organization information
- Description: Allows the app to read and write the organization and related resources, without a signed-in user. Related resources include things like subscribed skus and tenant branding information.
- ID: 292d869f-3427-49a8-9dab-8c70152b74e9
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write organization information
- Description: Allows the app to read and write the organization and related resources, on behalf of the signed-in user. Related resources include things like subscribed skus and tenant branding information.
- ID: 46ca0847-7e6b-426e-9775-ea810a948356
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (76)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/administrativeUnits/{id}/extensions/{id}` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Update-MgBetaAdministrativeUnitExtension |
| DELETE | `/administrativeUnits/{id}/extensions/{id}` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgBetaAdministrativeUnitExtension |
| PATCH | `/devices/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Update-MgBetaDeviceExtension, Update-MgDeviceExtension |
| DELETE | `/devices/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgBetaDeviceExtension, Remove-MgDeviceExtension |
| GET | `/directory/subscriptions` | v1.0, beta | Application |  | Organization.Read.All (Application) | Get-MgDirectorySubscription, Get-MgBetaDirectorySubscription |
| GET | `/directory/subscriptions(commerceSubscriptionId='{id}')` | v1.0, beta | Application |  | Organization.Read.All (Application) | Get-MgDirectorySubscriptionByCommerceSubscriptionId, Get-MgBetaDirectorySubscriptionByCommerceSubscriptionId, Get-MgBetaDirectorySubscriptionByOcpSubscriptionId |
| GET | `/directory/subscriptions/{id}` | v1.0, beta | Application |  | Organization.Read.All (Application) | Get-MgDirectorySubscription, Get-MgBetaDirectorySubscription |
| POST | `/drive/items/{id}/children` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) |  |
| PATCH | `/drive/items/{id}/extensions/{id}` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) |  |
| DELETE | `/drive/items/{id}/extensions/{id}` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) |  |
| POST | `/groups/{id}/events` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgGroupEvent, New-MgBetaGroupEvent |
| PATCH | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Update-MgBetaGroupEventExtension, Update-MgGroupEventExtension |
| DELETE | `/groups/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgBetaGroupEventExtension, Remove-MgGroupEventExtension |
| PATCH | `/groups/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Update-MgBetaGroupExtension, Update-MgGroupExtension |
| DELETE | `/groups/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgBetaGroupExtension, Remove-MgGroupExtension |
| PATCH | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Update-MgBetaGroupThreadPostExtension, Update-MgGroupThreadPostExtension |
| DELETE | `/groups/{id}/threads/{id}/posts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgBetaGroupThreadPostExtension, Remove-MgGroupThreadPostExtension |
| POST | `/groups/{id}/threads/{id}/posts/{id}/reply` | v1.0, beta | Application, Delegated | Delegated | Group-Conversation.ReadWrite.All (Application) | Invoke-MgReplyGroupThreadPost, Invoke-MgBetaReplyGroupThreadPost |
| DELETE | `/me/extensions/{id}` | v1.0 | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgUserExtension |
| DELETE | `/me/todo/lists/{id}/extensions/{id}` | v1.0 | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgUserTodoListExtension |
| DELETE | `/me/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0 | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgUserTodoListTaskExtension |
| GET | `/organization` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgOrganization, Get-MgBetaOrganization |
| GET | `/organization/{id}` | v1.0, beta | Application, Delegated |  | DeviceManagementServiceConfig.Read.All (Application) | Get-MgOrganization, Get-MgBetaOrganization |
| PATCH | `/organization/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgOrganization, Update-MgBetaOrganization |
| GET | `/organization/{id}/branding` | v1.0, beta | Application, Delegated |  | OrganizationalBranding.Read.All (Application), User.Read (Delegated) | Get-MgOrganizationBranding, Get-MgBetaOrganizationBranding |
| PATCH | `/organization/{id}/branding` | v1.0, beta | Application, Delegated |  | OrganizationalBranding.ReadWrite.All (Application) | Update-MgOrganizationBranding, Update-MgBetaOrganizationBranding |
| DELETE | `/organization/{id}/branding` | v1.0, beta | Delegated |  | OrganizationalBranding.ReadWrite.All (Delegated) | Remove-MgOrganizationBranding, Remove-MgBetaOrganizationBranding |
| GET | `/organization/{id}/branding/localizations` | v1.0, beta | Application, Delegated |  | OrganizationalBranding.Read.All (Application), User.Read (Delegated) | Get-MgOrganizationBrandingLocalization, Get-MgBetaOrganizationBrandingLocalization |
| POST | `/organization/{id}/branding/localizations` | v1.0, beta | Application, Delegated |  | OrganizationalBranding.ReadWrite.All (Application) | New-MgOrganizationBrandingLocalization, New-MgBetaOrganizationBrandingLocalization |
| GET | `/organization/{id}/branding/localizations/{id}` | v1.0, beta | Application, Delegated |  | OrganizationalBranding.Read.All (Application), User.Read (Delegated) | Get-MgOrganizationBrandingLocalization, Get-MgBetaOrganizationBrandingLocalization |
| PATCH | `/organization/{id}/branding/localizations/{id}` | v1.0, beta | Application, Delegated |  | OrganizationalBranding.ReadWrite.All (Application) | Update-MgOrganizationBrandingLocalization, Update-MgBetaOrganizationBrandingLocalization |
| DELETE | `/organization/{id}/branding/localizations/{id}` | v1.0, beta | Application, Delegated |  | OrganizationalBranding.ReadWrite.All (Application) | Remove-MgOrganizationBrandingLocalization, Remove-MgBetaOrganizationBrandingLocalization |
| GET | `/organization/{id}/branding/localizations/{id}/{id}` | v1.0, beta | Application, Delegated |  | OrganizationalBranding.Read.All (Application) |  |
| PUT | `/organization/{id}/branding/localizations/{id}/{id}` | v1.0, beta | Application, Delegated |  | OrganizationalBranding.ReadWrite.All (Application) |  |
| GET | `/organization/{id}/certificateBasedAuthConfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgOrganizationCertificateBasedAuthConfiguration, Get-MgBetaOrganizationCertificateBasedAuthConfiguration |
| POST | `/organization/{id}/certificateBasedAuthConfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgOrganizationCertificateBasedAuthConfiguration, New-MgBetaOrganizationCertificateBasedAuthConfiguration |
| GET | `/organization/{id}/certificateBasedAuthConfiguration/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgOrganizationCertificateBasedAuthConfiguration, Get-MgBetaOrganizationCertificateBasedAuthConfiguration |
| DELETE | `/organization/{id}/certificateBasedAuthConfiguration/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgOrganizationCertificateBasedAuthConfiguration, Remove-MgBetaOrganizationCertificateBasedAuthConfiguration |
| PATCH | `/organization/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Update-MgOrganizationExtension, Update-MgBetaOrganizationExtension |
| DELETE | `/organization/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgOrganizationExtension, Remove-MgBetaOrganizationExtension |
| GET | `/organization/{id}/settings/contactInsights` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaOrganizationSettingContactInsight |
| PATCH | `/organization/{id}/settings/contactInsights` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaOrganizationSettingContactInsight |
| PATCH | `/organization/{id}/settings/iteminsights` | beta | Delegated | Delegated |  | Update-MgBetaOrganizationSettingItemInsight |
| GET | `/organization/{id}/settings/microsoftApplicationDataAccess` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaOrganizationSettingMicrosoftApplicationDataAccess |
| PATCH | `/organization/{id}/settings/microsoftApplicationDataAccess` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaOrganizationSettingMicrosoftApplicationDataAccess |
| PATCH | `/organization/{id}/settings/peopleinsights` | beta | Delegated | Delegated |  | Update-MgBetaOrganizationSettingPersonInsight |
| PATCH | `/sites/{id}/extensions/{id}` | beta | Application, Delegated | Delegated | Files.ReadWrite.All (Application) |  |
| DELETE | `/sites/{id}/extensions/{id}` | beta | Application, Delegated | Delegated | Files.ReadWrite.All (Application) |  |
| GET | `/subscribedSkus` | v1.0, beta | Application, Delegated |  | LicenseAssignment.Read.All (Application) | Get-MgSubscribedSku, Get-MgBetaSubscribedSku |
| GET | `/subscribedSkus/{id}` | v1.0, beta | Application |  | LicenseAssignment.Read.All (Application) | Get-MgSubscribedSku, Get-MgBetaSubscribedSku |
| POST | `/users/{id}/contacts` | v1.0, beta | Application, Delegated | Delegated | Contacts.ReadWrite (Application) | New-MgUserContact, New-MgBetaUserContact |
| PATCH | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Update-MgUserContactExtension, Update-MgBetaUserContactExtension |
| DELETE | `/users/{id}/contacts/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgUserContactExtension, Remove-MgBetaUserContactExtension |
| POST | `/users/{id}/events` | v1.0, beta | Application, Delegated | Delegated | Calendars.ReadWrite (Application) | New-MgUserEvent, New-MgBetaUserEvent |
| PATCH | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Update-MgUserEventExtension, Update-MgBetaUserEventExtension |
| DELETE | `/users/{id}/events/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgUserEventExtension, Remove-MgBetaUserEventExtension |
| PATCH | `/users/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Update-MgUserExtension, Update-MgBetaUserExtension |
| DELETE | `/users/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgUserExtension, Remove-MgBetaUserExtension |
| POST | `/users/{id}/messages` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | New-MgUserMessage, New-MgBetaUserMessage |
| PATCH | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Update-MgUserMessageExtension, Update-MgBetaUserMessageExtension |
| DELETE | `/users/{id}/messages/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgUserMessageExtension, Remove-MgBetaUserMessageExtension |
| POST | `/users/{id}/notes` | v1.0, beta | Application, Delegated | Delegated | ShortNotes.ReadWrite.All (Application) |  |
| PATCH | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) |  |
| DELETE | `/users/{id}/notes/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) |  |
| POST | `/users/{id}/tasks/lists` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) |  |
| PATCH | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) |  |
| DELETE | `/users/{id}/tasks/lists/{id}/extensions/{id}` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) |  |
| POST | `/users/{id}/tasks/lists/{id}/tasks` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) |  |
| PATCH | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) |  |
| DELETE | `/users/{id}/tasks/lists/{id}/tasks/{id}/extensions/{id}` | beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) |  |
| POST | `/users/{id}/todo/lists` | v1.0, beta | Application, Delegated | Delegated | Tasks.ReadWrite.All (Application) | New-MgUserTodoList, New-MgBetaUserTodoList |
| PATCH | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Update-MgUserTodoListExtension, Update-MgBetaUserTodoListExtension |
| DELETE | `/users/{id}/todo/lists/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgUserTodoListExtension, Remove-MgBetaUserTodoListExtension |
| POST | `/users/{id}/todo/lists/{id}/tasks` | v1.0, beta | Application, Delegated | Delegated | Tasks.ReadWrite.All (Application) | New-MgUserTodoListTask, New-MgBetaUserTodoListTask |
| PATCH | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Update-MgUserTodoListTaskExtension, Update-MgBetaUserTodoListTaskExtension |
| DELETE | `/users/{id}/todo/lists/{id}/tasks/{id}/extensions/{id}` | v1.0, beta | Application, Delegated | Delegated | Mail.ReadWrite (Application) | Remove-MgUserTodoListTaskExtension, Remove-MgBetaUserTodoListTaskExtension |

## Data it exposes

- [basetask](https://learn.microsoft.com/graph/api/resources/basetask?view=graph-rest-1.0)
- [basetasklist](https://learn.microsoft.com/graph/api/resources/basetasklist?view=graph-rest-1.0)
- [certificateAuthority](https://learn.microsoft.com/graph/api/resources/certificateauthority?view=graph-rest-1.0)
- [companySubscription](https://learn.microsoft.com/graph/api/resources/companysubscription?view=graph-rest-1.0)
- [contact](https://learn.microsoft.com/graph/api/resources/contact?view=graph-rest-1.0)
- [contentCustomization](https://learn.microsoft.com/graph/api/resources/contentcustomization?view=graph-rest-1.0)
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
- [privacyProfile](https://learn.microsoft.com/graph/api/resources/privacyprofile?view=graph-rest-1.0)
- [resourceQuota](https://learn.microsoft.com/graph/api/resources/resourcequota?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
- [subscribedSku](https://learn.microsoft.com/graph/api/resources/subscribedsku?view=graph-rest-1.0)
- [todoTask](https://learn.microsoft.com/graph/api/resources/todotask?view=graph-rest-1.0)
- [todoTaskList](https://learn.microsoft.com/graph/api/resources/todotasklist?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
