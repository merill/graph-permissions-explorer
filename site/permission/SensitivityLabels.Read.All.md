# SensitivityLabels.Read.All

> Allows the app to get sensitivity labels.

Source: https://graphpermissions.merill.net/permission/SensitivityLabels.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Get labels tenant scope.
- Description: Allows the app to get sensitivity labels.
- ID: e46a01e9-b2cf-4d89-8424-bcdc6dd445ab
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

### Delegated

- Display name: Get labels app scope.
- Description: Allows the app to get sensitivity labels.
- ID: 8b377c27-ea19-4863-a948-8a8588c8f2c3
- Admin consent required: Yes
- Microsoft privilege level: 1 (Low)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/dataSecurityAndGovernance/sensitivityLabels` | v1.0, beta | Application, Delegated |  | SensitivityLabel.Read (Application) | Get-MgSecurityDataSecurityAndGovernanceSensitivityLabel, Get-MgBetaSecurityDataSecurityAndGovernanceSensitivityLabel |
| GET | `/security/dataSecurityAndGovernance/sensitivityLabels/{id}` | v1.0, beta | Application, Delegated |  | SensitivityLabel.Read (Application) | Get-MgSecurityDataSecurityAndGovernanceSensitivityLabel, Get-MgBetaSecurityDataSecurityAndGovernanceSensitivityLabel |
| GET | `/security/dataSecurityAndGovernance/sensitivityLabels/{id}/rights` | v1.0, beta | Application, Delegated |  | SensitivityLabel.Read (Application) | Get-MgSecurityDataSecurityAndGovernanceSensitivityLabelRight, Get-MgBetaSecurityDataSecurityAndGovernanceSensitivityLabelRight |
| GET | `/users/{id}/security/dataSecurityAndGovernance/sensitivityLabels` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/security/dataSecurityAndGovernance/sensitivityLabels/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [sensitivityLabel](https://learn.microsoft.com/graph/api/resources/security-sensitivitylabel?view=graph-rest-1.0)
- [usagerights](https://learn.microsoft.com/graph/api/resources/usagerights?view=graph-rest-1.0)
