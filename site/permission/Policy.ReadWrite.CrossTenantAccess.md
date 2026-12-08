# Policy.ReadWrite.CrossTenantAccess

> Allows the app to read and write your organization's cross-tenant access policies and configuration for automatic user consent settings to suppress consent prompts for users of the other tenant on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Policy.ReadWrite.CrossTenantAccess.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read and write your organization's cross tenant access policies
- Description: Allows the app to read and write your organization's cross-tenant access policies and configuration for automatic user consent settings to suppress consent prompts for users of the other tenant on behalf of the signed-in user.
- ID: 338163d7-f101-4c92-94ba-ca46fe52447c
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write your organization's cross tenant access policies
- Description: Allows the app to read and write your organization's cross-tenant access policies and configuration for automatic user consent settings to suppress consent prompts for users of the other tenant on behalf of the signed-in user.
- ID: 014b43d0-6ed4-4fc6-84dc-4b6f7bae7d85
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (21)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/policies/crossTenantAccessPolicy` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgPolicyCrossTenantAccessPolicy, Get-MgBetaPolicyCrossTenantAccessPolicy |
| PATCH | `/policies/crossTenantAccessPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPolicyCrossTenantAccessPolicy, Update-MgBetaPolicyCrossTenantAccessPolicy |
| GET | `/policies/crossTenantAccessPolicy/default` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgPolicyCrossTenantAccessPolicyDefault, Get-MgBetaPolicyCrossTenantAccessPolicyDefault |
| PATCH | `/policies/crossTenantAccessPolicy/default` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPolicyCrossTenantAccessPolicyDefault, Update-MgBetaPolicyCrossTenantAccessPolicyDefault |
| POST | `/policies/crossTenantAccessPolicy/default/resetToSystemDefault` | v1.0, beta | Application, Delegated | Application, Delegated |  | Reset-MgPolicyCrossTenantAccessPolicyDefaultToSystemDefault, Reset-MgBetaPolicyCrossTenantAccessPolicyDefaultToSystemDefault |
| GET | `/policies/crossTenantAccessPolicy/partners` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgPolicyCrossTenantAccessPolicyPartner, Get-MgBetaPolicyCrossTenantAccessPolicyPartner |
| POST | `/policies/crossTenantAccessPolicy/partners` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgPolicyCrossTenantAccessPolicyPartner, New-MgBetaPolicyCrossTenantAccessPolicyPartner |
| GET | `/policies/crossTenantAccessPolicy/partners/{id}` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgPolicyCrossTenantAccessPolicyPartner, Get-MgBetaPolicyCrossTenantAccessPolicyPartner |
| PATCH | `/policies/crossTenantAccessPolicy/partners/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPolicyCrossTenantAccessPolicyPartner, Update-MgBetaPolicyCrossTenantAccessPolicyPartner |
| DELETE | `/policies/crossTenantAccessPolicy/partners/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgPolicyCrossTenantAccessPolicyPartner, Remove-MgBetaPolicyCrossTenantAccessPolicyPartner |
| GET | `/policies/crossTenantAccessPolicy/partners/{id}/identitySynchronization` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgPolicyCrossTenantAccessPolicyPartnerIdentitySynchronization, Get-MgBetaPolicyCrossTenantAccessPolicyPartnerIdentitySynchronization |
| PUT | `/policies/crossTenantAccessPolicy/partners/{id}/identitySynchronization` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgPolicyCrossTenantAccessPolicyPartnerIdentitySynchronization, Set-MgBetaPolicyCrossTenantAccessPolicyPartnerIdentitySynchronization |
| PATCH | `/policies/crossTenantAccessPolicy/partners/{id}/identitySynchronization` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/policies/crossTenantAccessPolicy/partners/{id}/identitySynchronization` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgPolicyCrossTenantAccessPolicyPartnerIdentitySynchronization, Remove-MgBetaPolicyCrossTenantAccessPolicyPartnerIdentitySynchronization |
| GET | `/policies/crossTenantAccessPolicy/templates/multiTenantOrganizationIdentitySynchronization` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgPolicyCrossTenantAccessPolicyTemplateMultiTenantOrganizationIdentitySynchronization, Get-MgBetaPolicyCrossTenantAccessPolicyTemplateMultiTenantOrganizationIdentitySynchronization |
| PATCH | `/policies/crossTenantAccessPolicy/templates/multiTenantOrganizationIdentitySynchronization` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPolicyCrossTenantAccessPolicyTemplateMultiTenantOrganizationIdentitySynchronization, Update-MgBetaPolicyCrossTenantAccessPolicyTemplateMultiTenantOrganizationIdentitySynchronization |
| POST | `/policies/crossTenantAccessPolicy/templates/multiTenantOrganizationIdentitySynchronization/resetToDefaultSettings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Reset-MgPolicyCrossTenantAccessPolicyTemplateMultiTenantOrganizationIdentitySynchronizationToDefaultSetting, Reset-MgBetaPolicyCrossTenantAccessPolicyTemplateMultiTenantOrganizationIdentitySynchronizationToDefaultSetting |
| GET | `/policies/crossTenantAccessPolicy/templates/multiTenantOrganizationPartnerConfiguration` | v1.0, beta | Application, Delegated |  | Policy.Read.All (Application) | Get-MgPolicyCrossTenantAccessPolicyTemplateMultiTenantOrganizationPartnerConfiguration, Get-MgBetaPolicyCrossTenantAccessPolicyTemplateMultiTenantOrganizationPartnerConfiguration |
| PATCH | `/policies/crossTenantAccessPolicy/templates/multiTenantOrganizationPartnerConfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgPolicyCrossTenantAccessPolicyTemplateMultiTenantOrganizationPartnerConfiguration, Update-MgBetaPolicyCrossTenantAccessPolicyTemplateMultiTenantOrganizationPartnerConfiguration |
| POST | `/policies/crossTenantAccessPolicy/templates/multiTenantOrganizationPartnerConfiguration/resetToDefaultSettings` | v1.0, beta | Application, Delegated | Application, Delegated |  | Reset-MgPolicyCrossTenantAccessPolicyTemplateMultiTenantOrganizationPartnerConfigurationToDefaultSetting, Reset-MgBetaPolicyCrossTenantAccessPolicyTemplateMultiTenantOrganizationPartnerConfigurationToDefaultSetting |
| DELETE | `/policies/deletedItems/crossTenantPartners/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaPolicyDeletedItemCrossTenantPartner |

## Data it exposes

- [conditionalAccessPolicy](https://learn.microsoft.com/graph/api/resources/conditionalaccesspolicy?view=graph-rest-1.0)
- [crossTenantAccessPolicy](https://learn.microsoft.com/graph/api/resources/crosstenantaccesspolicy?view=graph-rest-1.0)
- [crossTenantAccessPolicyAppServiceConnectSetting](https://learn.microsoft.com/graph/api/resources/crosstenantaccesspolicyappserviceconnectsetting?view=graph-rest-1.0)
- [crossTenantAccessPolicyB2BSetting](https://learn.microsoft.com/graph/api/resources/crosstenantaccesspolicyb2bsetting?view=graph-rest-1.0)
- [crossTenantAccessPolicyConfigurationDefault](https://learn.microsoft.com/graph/api/resources/crosstenantaccesspolicyconfigurationdefault?view=graph-rest-1.0)
- [crossTenantAccessPolicyConfigurationPartner](https://learn.microsoft.com/graph/api/resources/crosstenantaccesspolicyconfigurationpartner?view=graph-rest-1.0)
- [crossTenantAccessPolicyInboundTrust](https://learn.microsoft.com/graph/api/resources/crosstenantaccesspolicyinboundtrust?view=graph-rest-1.0)
- [crossTenantAccessPolicyM365CollaborationInboundSetting](https://learn.microsoft.com/graph/api/resources/crosstenantaccesspolicym365collaborationinboundsetting?view=graph-rest-1.0)
- [crossTenantAccessPolicyM365CollaborationOutboundSetting](https://learn.microsoft.com/graph/api/resources/crosstenantaccesspolicym365collaborationoutboundsetting?view=graph-rest-1.0)
- [crossTenantAccessPolicyTenantRestrictions](https://learn.microsoft.com/graph/api/resources/crosstenantaccesspolicytenantrestrictions?view=graph-rest-1.0)
- [crossTenantGroupSyncInbound](https://learn.microsoft.com/graph/api/resources/crosstenantgroupsyncinbound?view=graph-rest-1.0)
- [crossTenantIdentitySyncPolicyPartner](https://learn.microsoft.com/graph/api/resources/crosstenantidentitysyncpolicypartner?view=graph-rest-1.0)
- [crossTenantUserSyncInbound](https://learn.microsoft.com/graph/api/resources/crosstenantusersyncinbound?view=graph-rest-1.0)
- [inboundOutboundPolicyConfiguration](https://learn.microsoft.com/graph/api/resources/inboundoutboundpolicyconfiguration?view=graph-rest-1.0)
- [multiTenantOrganizationIdentitySyncPolicyTemplate](https://learn.microsoft.com/graph/api/resources/multitenantorganizationidentitysyncpolicytemplate?view=graph-rest-1.0)
- [multiTenantOrganizationPartnerConfigurationTemplate](https://learn.microsoft.com/graph/api/resources/multitenantorganizationpartnerconfigurationtemplate?view=graph-rest-1.0)
- [namedLocation](https://learn.microsoft.com/graph/api/resources/namedlocation?view=graph-rest-1.0)
- [policyDeletableItem](https://learn.microsoft.com/graph/api/resources/policydeletableitem?view=graph-rest-1.0)
