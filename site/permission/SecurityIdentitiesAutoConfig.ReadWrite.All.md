# SecurityIdentitiesAutoConfig.ReadWrite.All

> Allows the app to read and write the sensors window auditing configuration of the signed in user

Source: https://graphpermissions.merill.net/permission/SecurityIdentitiesAutoConfig.ReadWrite.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read and write sensors window auditing configuration
- Description: Allows the app to read and write sensors window auditing configuration without a signed-in user
- ID: 4f1f0deb-08d1-4ffb-8cca-21dfc362b7c0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write sensors window auditing configuration
- Description: Allows the app to read and write the sensors window auditing configuration of the signed in user
- ID: b810fdb4-8733-43bd-9b37-fddb7215c69f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/security/identities/settings/autoAuditingConfiguration` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/security/identities/settings/autoAuditingConfiguration` | v1.0 | Application, Delegated | Application, Delegated |  | Update-MgSecurityIdentitySettingAutoAuditingConfiguration |

## Data it exposes

- [autoAuditingConfiguration](https://learn.microsoft.com/graph/api/resources/security-autoauditingconfiguration?view=graph-rest-1.0)
