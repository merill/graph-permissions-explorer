# SensitivityLabel.Read

> Allows the app to get sensitivity labels.

Source: https://graphpermissions.merill.net/permission/SensitivityLabel.Read.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Get labels application scope.
- Description: Allows the app to get sensitivity labels.
- ID: 3b8e7aad-f6e3-4299-83f8-6fc6a5777f0b
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

### Delegated

- Display name: Get labels user scope.
- Description: Allows the app to get sensitivity labels.
- ID: 1aeb73ce-68d7-49b7-913a-eedc80844551
- Admin consent required: Yes
- Microsoft privilege level: 1 (Low)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/dataSecurityAndGovernance/sensitivityLabels` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityDataSecurityAndGovernanceSensitivityLabel, Get-MgBetaSecurityDataSecurityAndGovernanceSensitivityLabel |
| GET | `/security/dataSecurityAndGovernance/sensitivityLabels/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityDataSecurityAndGovernanceSensitivityLabel, Get-MgBetaSecurityDataSecurityAndGovernanceSensitivityLabel |
| GET | `/security/dataSecurityAndGovernance/sensitivityLabels/{id}/rights` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgSecurityDataSecurityAndGovernanceSensitivityLabelRight, Get-MgBetaSecurityDataSecurityAndGovernanceSensitivityLabelRight |

## Data it exposes

- [sensitivityLabel](https://learn.microsoft.com/graph/api/resources/security-sensitivitylabel?view=graph-rest-1.0)
- [usagerights](https://learn.microsoft.com/graph/api/resources/usagerights?view=graph-rest-1.0)
