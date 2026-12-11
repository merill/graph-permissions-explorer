# SensitivityLabel.Evaluate.All

> Allows the app to evaluate all sensitivity label.

Source: https://graphpermissions.merill.net/permission/SensitivityLabel.Evaluate.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Evaluate labels tenant scope.
- Description: Allows the app to evaluate all sensitivity label.
- ID: 986fa56a-6680-4aac-af09-4d1765376739
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Evaluate labels tenant scope.
- Description: Allows the app to evaluate all sensitivity label.
- ID: a42e3c42-b31e-4919-b699-696dca5dc9e7
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/informationProtection/sensitivityLabels/evaluate` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/dataSecurityAndGovernance/sensitivityLabels/computeInheritance` | v1.0, beta | Application, Delegated |  | SensitivityLabel.Evaluate (Application) |  |
| GET | `/security/dataSecurityAndGovernance/sensitivityLabels/computeInheritance(labelIds={id},locale={id},contentFormats={id})` | v1.0, beta | Application, Delegated |  | SensitivityLabel.Evaluate (Application) | Invoke-MgComputeSecurityDataSecurityAndGovernanceSensitivityLabelInheritance, Invoke-MgBetaComputeSecurityDataSecurityAndGovernanceSensitivityLabelInheritance |
| POST | `/security/dataSecurityAndGovernance/sensitivityLabels/computeRightsAndInheritance` | v1.0, beta | Application, Delegated |  | SensitivityLabel.Evaluate (Application) | Invoke-MgAndSecurityDataSecurityAndGovernanceSensitivityLabel, Invoke-MgBetaAndSecurityDataSecurityAndGovernanceSensitivityLabel |
| GET | `/users/{id}/security/dataSecurityAndGovernance/sensitivityLabels/computeInheritance` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/security/dataSecurityAndGovernance/sensitivityLabels/computeInheritance(labelIds={id},locale={id},contentFormats={id})` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [computeRightsAndInheritanceResult](https://learn.microsoft.com/graph/api/resources/computerightsandinheritanceresult?view=graph-rest-1.0)
- [protectedContent](https://learn.microsoft.com/graph/api/resources/protectedcontent?view=graph-rest-1.0)
- [sensitivityLabel](https://learn.microsoft.com/graph/api/resources/security-sensitivitylabel?view=graph-rest-1.0)
