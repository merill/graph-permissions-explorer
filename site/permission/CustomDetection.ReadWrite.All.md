# CustomDetection.ReadWrite.All

> Allows the app to read and write custom detection rules on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CustomDetection.ReadWrite.All.html
Data checked: 2026-12-24

## Permission types

### Application

- Display name: Read and write all custom detection rules
- Description: Allows the app to read and write custom detection rules without a signed-in user.
- ID: e0fd9c8d-a12e-4cc9-9827-20c8c3cd6fb8
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write custom detection rules
- Description: Allows the app to read and write custom detection rules on behalf of the signed-in user.
- ID: c34088fb-0649-4714-af0b-bcbfec155897
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/rules/detectionRules` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityRuleDetectionRule |
| POST | `/security/rules/detectionRules` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgBetaSecurityRuleDetectionRule |
| PATCH | `/security/rules/detectionRules` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/security/rules/detectionRules` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/rules/detectionRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityRuleDetectionRule |
| POST | `/security/rules/detectionRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/security/rules/detectionRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgBetaSecurityRuleDetectionRule |
| DELETE | `/security/rules/detectionRules/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaSecurityRuleDetectionRule |

## Data it exposes

- [enums-security](https://learn.microsoft.com/graph/api/resources/enums-security?view=graph-rest-1.0)
- [alert](https://learn.microsoft.com/graph/api/resources/security-alert?view=graph-rest-1.0)
- [detectionAction](https://learn.microsoft.com/graph/api/resources/security-detectionaction?view=graph-rest-1.0)
- [detectionRule](https://learn.microsoft.com/graph/api/resources/security-detectionrule?view=graph-rest-1.0)
- [entityMapping](https://learn.microsoft.com/graph/api/resources/security-entitymapping?view=graph-rest-1.0)
- [entityMappingConfiguration](https://learn.microsoft.com/graph/api/resources/security-entitymappingconfiguration?view=graph-rest-1.0)
- [queryCondition](https://learn.microsoft.com/graph/api/resources/security-querycondition?view=graph-rest-1.0)
- [ruleSchedule](https://learn.microsoft.com/graph/api/resources/security-ruleschedule?view=graph-rest-1.0)
