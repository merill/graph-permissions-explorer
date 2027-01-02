# AutomationPlaybooks.ReadExecutions.All

> Allows the app to read all security playbook executions on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AutomationPlaybooks.ReadExecutions.All.html
Last changed: 2026-12-08 (new permission)
Data checked: 2027-01-02

## Permission types

### Application

- Display name: Read all security playbook executions
- Description: Allows the app to read all security playbook executions without a signed-in user.
- ID: 87d89551-9fa8-4d45-a8b3-14fbea15e92b
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

### Delegated

- Display name: Read all security playbook executions
- Description: Allows the app to read all security playbook executions on behalf of the signed-in user.
- ID: 4bbc32e8-2681-4b09-aabe-2216d0f4208f
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/automation/playbooks/{id}/executions/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [playbookExecution](https://learn.microsoft.com/graph/api/resources/security-automation-playbookexecution?view=graph-rest-1.0)
