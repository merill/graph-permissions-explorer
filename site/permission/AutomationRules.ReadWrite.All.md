# AutomationRules.ReadWrite.All

> Allows the app to read and write all security automation rules, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AutomationRules.ReadWrite.All.html
Data checked: 2026-12-20

## Permission types

### Application

- Display name: Read and write all security automation rules
- Description: Allows the app to read and write all security automation rules, without a signed-in user.
- ID: 7204d4f0-1c22-42ce-adf2-a9f29db01c68
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all security automation rules
- Description: Allows the app to read and write all security automation rules, on behalf of the signed-in user.
- ID: 8319ce7f-47f7-4c79-b118-9690338f9356
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/automation/rules` | beta | Application, Delegated |  | AutomationRules.Read.All (Application) |  |
| POST | `/security/automation/rules` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/automation/rules/{id}` | beta | Application, Delegated |  | AutomationRules.Read.All (Application) |  |
| PATCH | `/security/automation/rules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/security/automation/rules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [propertyCondition](https://learn.microsoft.com/graph/api/resources/security-automation-propertycondition?view=graph-rest-1.0)
- [rule](https://learn.microsoft.com/graph/api/resources/security-automation-rule?view=graph-rest-1.0)
- [ruleAction](https://learn.microsoft.com/graph/api/resources/security-automation-ruleaction?view=graph-rest-1.0)
- [security-automation-rulecondition](https://learn.microsoft.com/graph/api/resources/security-automation-rulecondition?view=graph-rest-1.0)
- [security-automation-rules-overview](https://learn.microsoft.com/graph/api/resources/security-automation-rules-overview?view=graph-rest-1.0)
- [ruleTrigger](https://learn.microsoft.com/graph/api/resources/security-automation-ruletrigger?view=graph-rest-1.0)
