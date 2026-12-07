# CaseManagement.ConfigManage.All

> Allows the app to create, read, update, and delete case management configuration, such as SLA policies, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CaseManagement.ConfigManage.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Manage case management configuration
- Description: Allows the app to create, read, update, and delete case management configuration, such as SLA policies, without a signed-in user.
- ID: 010650d3-1605-49e9-b242-230afecb9dc5
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Manage case management configuration
- Description: Allows the app to create, read, update, and delete case management configuration, such as SLA policies, on behalf of the signed-in user.
- ID: ee412db8-63b1-4e10-86fa-41c4a4b59eb5
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/caseManagement/caseTypeConfigurations/{id}/slaPolicies` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) |  |
| POST | `/security/caseManagement/caseTypeConfigurations/{id}/slaPolicies` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/caseManagement/caseTypeConfigurations/{id}/slaPolicies/{id}` | beta | Application, Delegated |  | CaseManagement.Read.All (Application) |  |
| PATCH | `/security/caseManagement/caseTypeConfigurations/{id}/slaPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/security/caseManagement/caseTypeConfigurations/{id}/slaPolicies/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [caseTypeConfiguration](https://learn.microsoft.com/graph/api/resources/security-casemanagement-casetypeconfiguration?view=graph-rest-1.0)
- [slaPolicyCriteriaBlock](https://learn.microsoft.com/graph/api/resources/security-casemanagement-slapolicycriteriablock?view=graph-rest-1.0)
- [slaPolicyDefinition](https://learn.microsoft.com/graph/api/resources/security-casemanagement-slapolicydefinition?view=graph-rest-1.0)
- [slaPolicyRecalculateCondition](https://learn.microsoft.com/graph/api/resources/security-casemanagement-slapolicyrecalculatecondition?view=graph-rest-1.0)
- [slaPolicyTimer](https://learn.microsoft.com/graph/api/resources/security-casemanagement-slapolicytimer?view=graph-rest-1.0)
