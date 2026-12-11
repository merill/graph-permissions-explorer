# HardDeletionSetting.ReadWrite.Enable

> Allows the app to enable hard deletion protection settings on users, applications, groups, and service principals on behalf of the signed-in user. Requires Global Administrator or Backup Administrator role.

Source: https://graphpermissions.merill.net/permission/HardDeletionSetting.ReadWrite.Enable.html
Last changed: 2026-12-05 (1 API added)
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Enable hard deletion protection settings
- Description: Allows the app to enable hard deletion protection settings on users, applications, groups, and service principals without a signed-in user. Requires Global Administrator or Backup Administrator role.
- ID: 87f25f46-ce1e-47ed-935c-9d70b296f060
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Enable hard deletion protection settings
- Description: Allows the app to enable hard deletion protection settings on users, applications, groups, and service principals on behalf of the signed-in user. Requires Global Administrator or Backup Administrator role.
- ID: 969ac762-bace-4685-8f56-a496211ea8e8
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/applications(appId='{id}')` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) | Update-MgApplicationByAppId, Update-MgApplicationByUniqueName, Update-MgBetaApplicationByAppId, Update-MgBetaApplicationByUniqueName |
| PATCH | `/applications/{id}` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) | Update-MgApplication, Update-MgBetaApplication |
| PATCH | `/groups/{id}` | v1.0, beta | Application, Delegated |  | Group-NestingSupport.ReadWrite.All (Application), Device.Read.All (Delegated) | Update-MgGroup, Update-MgBetaGroup |
| PATCH | `/me` | beta | Application, Delegated |  | User-Mail.ReadWrite.All (Application), User.ReadWrite (Delegated) | Update-MgBetaUser |
| PATCH | `/servicePrincipals(appId='{id}')` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) | Update-MgServicePrincipalByAppId, Update-MgBetaServicePrincipalByAppId |
| PATCH | `/servicePrincipals/{id}` | v1.0, beta | Application, Delegated |  | Application.ReadWrite.OwnedBy (Application) | Update-MgServicePrincipal, Update-MgBetaServicePrincipal |
| PATCH | `/users/{id}` | v1.0, beta | Application, Delegated |  |  | Update-MgUser, Update-MgBetaUser |

## Data it exposes

- [addIn](https://learn.microsoft.com/graph/api/resources/addin?view=graph-rest-1.0)
- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [agentIdentityBlueprintPrincipal](https://learn.microsoft.com/graph/api/resources/agentidentityblueprintprincipal?view=graph-rest-1.0)
- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [allowedTenantsAudience](https://learn.microsoft.com/graph/api/resources/allowedtenantsaudience?view=graph-rest-1.0)
- [apiApplication](https://learn.microsoft.com/graph/api/resources/apiapplication?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [appRole](https://learn.microsoft.com/graph/api/resources/approle?view=graph-rest-1.0)
- [assignedLabel](https://learn.microsoft.com/graph/api/resources/assignedlabel?view=graph-rest-1.0)
- [assignedLicense](https://learn.microsoft.com/graph/api/resources/assignedlicense?view=graph-rest-1.0)
- [customSecurityAttributeValue](https://learn.microsoft.com/graph/api/resources/customsecurityattributevalue?view=graph-rest-1.0)
- [employeeOrgData](https://learn.microsoft.com/graph/api/resources/employeeorgdata?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [groupWritebackConfiguration](https://learn.microsoft.com/graph/api/resources/groupwritebackconfiguration?view=graph-rest-1.0)
- [informationalUrl](https://learn.microsoft.com/graph/api/resources/informationalurl?view=graph-rest-1.0)
- [keyCredential](https://learn.microsoft.com/graph/api/resources/keycredential?view=graph-rest-1.0)
- [objectIdentity](https://learn.microsoft.com/graph/api/resources/objectidentity?view=graph-rest-1.0)
- [onPremisesExtensionAttributes](https://learn.microsoft.com/graph/api/resources/onpremisesextensionattributes?view=graph-rest-1.0)
- [onPremisesPublishing](https://learn.microsoft.com/graph/api/resources/onpremisespublishing?view=graph-rest-1.0)
- [organization](https://learn.microsoft.com/graph/api/resources/organization?view=graph-rest-1.0)
- [parentalControlSettings](https://learn.microsoft.com/graph/api/resources/parentalcontrolsettings?view=graph-rest-1.0)
- [passwordCredential](https://learn.microsoft.com/graph/api/resources/passwordcredential?view=graph-rest-1.0)
- [passwordProfile](https://learn.microsoft.com/graph/api/resources/passwordprofile?view=graph-rest-1.0)
- [publicClientApplication](https://learn.microsoft.com/graph/api/resources/publicclientapplication?view=graph-rest-1.0)
- [requiredResourceAccess](https://learn.microsoft.com/graph/api/resources/requiredresourceaccess?view=graph-rest-1.0)
- [samlSingleSignOnSettings](https://learn.microsoft.com/graph/api/resources/samlsinglesignonsettings?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [signInAudienceRestrictionsBase](https://learn.microsoft.com/graph/api/resources/signinaudiencerestrictionsbase?view=graph-rest-1.0)
- [spaApplication](https://learn.microsoft.com/graph/api/resources/spaapplication?view=graph-rest-1.0)
- [unrestrictedAudience](https://learn.microsoft.com/graph/api/resources/unrestrictedaudience?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [users](https://learn.microsoft.com/graph/api/resources/users?view=graph-rest-1.0)
- [webApplication](https://learn.microsoft.com/graph/api/resources/webapplication?view=graph-rest-1.0)
- [windowsApplication](https://learn.microsoft.com/graph/api/resources/windowsapplication?view=graph-rest-1.0)
