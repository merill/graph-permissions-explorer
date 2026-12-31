# AutomationPlaybooks.ReadWriteExecutions.All

> Allows the app to create and read all security playbook executions on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AutomationPlaybooks.ReadWriteExecutions.All.html
Last changed: 2026-12-08 (new permission)
Data checked: 2026-12-31

## Permission types

### Application

- Display name: Create and read all security playbook executions
- Description: Allows the app to create and read all security playbook executions without a signed-in user.
- ID: e5b6e2ad-52f5-4c7b-8adf-44cc872ef2e1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Create and read all security playbook executions
- Description: Allows the app to create and read all security playbook executions on behalf of the signed-in user.
- ID: 5fb5a676-bb4d-4456-b19b-ad7b8012ab6b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/security/automation/playbooks/{id}/executions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/automation/playbooks/{id}/executions/{id}` | beta | Application, Delegated |  | AutomationPlaybooks.ReadExecutions.All (Application) |  |

## Data it exposes

- [playbook](https://learn.microsoft.com/graph/api/resources/security-automation-playbook?view=graph-rest-1.0)
- [playbookExecution](https://learn.microsoft.com/graph/api/resources/security-automation-playbookexecution?view=graph-rest-1.0)
- [playbookExecutionTarget](https://learn.microsoft.com/graph/api/resources/security-automation-playbookexecutiontarget?view=graph-rest-1.0)
