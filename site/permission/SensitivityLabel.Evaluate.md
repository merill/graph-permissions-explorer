# SensitivityLabel.Evaluate

> Allow the app to determine if there is any sensitivity label to be applied automatically to the content or recommended to the user for manual application, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/SensitivityLabel.Evaluate.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Evaluate sensitivity labels
- Description: Allow the app to determine if there is any sensitivity label to be applied automatically to the content or recommended to the user for manual application, without a signed-in user.
- ID: 57f0b71b-a759-45a0-9a0f-cc099fbd9a44
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Evaluate sensitivity labels
- Description: Allow the app to determine if there is any sensitivity label to be applied automatically to the content or recommended to the user for manual application, on behalf of the signed-in user.
- ID: a4633e44-d355-4474-99df-8c2de6b0e39e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/dataSecurityAndGovernance/sensitivityLabels/computeInheritance` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/dataSecurityAndGovernance/sensitivityLabels/computeInheritance(labelIds={id},locale={id},contentFormats={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgComputeSecurityDataSecurityAndGovernanceSensitivityLabelInheritance, Invoke-MgBetaComputeSecurityDataSecurityAndGovernanceSensitivityLabelInheritance |
| POST | `/security/dataSecurityAndGovernance/sensitivityLabels/computeRightsAndInheritance` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgAndSecurityDataSecurityAndGovernanceSensitivityLabel, Invoke-MgBetaAndSecurityDataSecurityAndGovernanceSensitivityLabel |

## Data it exposes

- [computeRightsAndInheritanceResult](https://learn.microsoft.com/graph/api/resources/computerightsandinheritanceresult?view=graph-rest-1.0)
- [protectedContent](https://learn.microsoft.com/graph/api/resources/protectedcontent?view=graph-rest-1.0)
- [sensitivityLabel](https://learn.microsoft.com/graph/api/resources/security-sensitivitylabel?view=graph-rest-1.0)
