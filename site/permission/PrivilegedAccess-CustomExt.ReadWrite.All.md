# PrivilegedAccess-CustomExt.ReadWrite.All

> Allows the app to read and write Privileged Access (PIM) custom extensions for your organization, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/PrivilegedAccess-CustomExt.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write Privileged Access (PIM) custom extensions
- Description: Allows the app to read and write Privileged Access (PIM) custom extensions for your organization, without a signed-in user.
- ID: 124325f3-0c46-4c57-a050-d6d1a82510f6
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write Privileged Access (PIM) custom extensions
- Description: Allows the app to read and write Privileged Access (PIM) custom extensions for your organization, without a signed-in user.
- ID: 157efa76-20fd-4db4-876e-90c049322467
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/privilegedAccess/customExtensions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessCustomExtension |
| POST | `/identityGovernance/privilegedAccess/customExtensions` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityGovernancePrivilegedAccessCustomExtension |
| GET | `/identityGovernance/privilegedAccess/customExtensions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessCustomExtension |
| PATCH | `/identityGovernance/privilegedAccess/customExtensions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgIdentityGovernancePrivilegedAccessCustomExtension |
| DELETE | `/identityGovernance/privilegedAccess/customExtensions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgIdentityGovernancePrivilegedAccessCustomExtension |

## Data it exposes

- [customExtensionAuthenticationConfiguration](https://learn.microsoft.com/graph/api/resources/customextensionauthenticationconfiguration?view=graph-rest-1.0)
- [customExtensionClientConfiguration](https://learn.microsoft.com/graph/api/resources/customextensionclientconfiguration?view=graph-rest-1.0)
- [customExtensionEndpointConfiguration](https://learn.microsoft.com/graph/api/resources/customextensionendpointconfiguration?view=graph-rest-1.0)
- [enums](https://learn.microsoft.com/graph/api/resources/enums?view=graph-rest-1.0)
- [roleManagementCustomCalloutExtension](https://learn.microsoft.com/graph/api/resources/rolemanagementcustomcalloutextension?view=graph-rest-1.0)
