# Policy.ReadWrite.Authorization

> Allows the app to read and write your organization's authorization policy on behalf of the signed-in user.  For example, authorization policies can control some of the permissions that the out-of-the-box user role has by default.

Source: https://graphpermissions.merill.net/permission/Policy.ReadWrite.Authorization.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write your organization's authorization policy
- Description: Allows the app to read and write your organization's authorization policy without a signed in user. For example, authorization policies can control some of the permissions that the out-of-the-box user role has by default.
- ID: fb221be6-99f2-473f-bd32-01c6a0e9ca3b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write your organization's authorization policy
- Description: Allows the app to read and write your organization's authorization policy on behalf of the signed-in user.  For example, authorization policies can control some of the permissions that the out-of-the-box user role has by default.
- ID: edd3c878-b384-41fd-95ad-e7407dd775be
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/groups/{id}/settings/{id}` | v1.0, beta | Application, Delegated |  | GroupSettings.ReadWrite.All (Application) | Update-MgGroupSetting, Update-MgBetaGroupSetting |
| DELETE | `/groups/{id}/settings/{id}` | v1.0, beta | Application, Delegated |  | GroupSettings.ReadWrite.All (Application) | Remove-MgGroupSetting, Remove-MgBetaGroupSetting |
| PATCH | `/groupSettings/{id}` | v1.0 | Application, Delegated |  | GroupSettings.ReadWrite.All (Application) |  |
| DELETE | `/groupSettings/{id}` | v1.0 | Application, Delegated |  | GroupSettings.ReadWrite.All (Application) |  |
| GET | `/policies/authorizationPolicy` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgPolicyAuthorizationPolicy, Get-MgBetaPolicyAuthorizationPolicy |
| PATCH | `/policies/authorizationPolicy` | v1.0 | Application, Delegated | Application, Delegated |  | Update-MgPolicyAuthorizationPolicy |
| PATCH | `/policies/authorizationPolicy/authorizationPolicy` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/settings/{id}` | beta | Application, Delegated |  | GroupSettings.ReadWrite.All (Application) | Update-MgBetaDirectorySetting |
| DELETE | `/settings/{id}` | beta | Application, Delegated |  | GroupSettings.ReadWrite.All (Application) | Remove-MgBetaDirectorySetting |

## Data it exposes

- [authorizationPolicy](https://learn.microsoft.com/graph/api/resources/authorizationpolicy?view=graph-rest-1.0)
- [defaultUserRolePermissions](https://learn.microsoft.com/graph/api/resources/defaultuserrolepermissions?view=graph-rest-1.0)
- [directorySetting](https://learn.microsoft.com/graph/api/resources/directorysetting?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [groupSetting](https://learn.microsoft.com/graph/api/resources/groupsetting?view=graph-rest-1.0)
- [settingValue](https://learn.microsoft.com/graph/api/resources/settingvalue?view=graph-rest-1.0)
