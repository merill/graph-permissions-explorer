# PrivilegedAccess-CustomExt.Read.All

> Allows the app to read Privileged Access (PIM) custom extensions for your organization, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/PrivilegedAccess-CustomExt.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read Privileged Access (PIM) custom extensions
- Description: Allows the app to read Privileged Access (PIM) custom extensions for your organization, without a signed-in user.
- ID: e7ebe2d9-6e26-487a-8286-191d623a6904
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Privileged Access (PIM) custom extensions
- Description: Allows the app to read Privileged Access (PIM) custom extensions for your organization, without a signed-in user.
- ID: bc04fe80-7e6a-4154-8b8f-d1e3465613bf
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/privilegedAccess/customExtensions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessCustomExtension |
| GET | `/identityGovernance/privilegedAccess/customExtensions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernancePrivilegedAccessCustomExtension |

## Data it exposes

- [roleManagementCustomCalloutExtension](https://learn.microsoft.com/graph/api/resources/rolemanagementcustomcalloutextension?view=graph-rest-1.0)
