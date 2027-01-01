# AutomationPlaybooks.ReadWrite.All

> Allows the app to list security playbooks and read, create, update, and delete generated playbooks on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AutomationPlaybooks.ReadWrite.All.html
Last changed: 2026-12-17 (2 APIs added)
Data checked: 2027-01-01

## Permission types

### Application

- Display name: Read and write all security playbooks
- Description: Allows the app to list security playbooks and read, create, update, and delete generated playbooks without a signed-in user.
- ID: 4aef8a20-4652-4d8d-8e04-7b24a298ad65
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all security playbooks
- Description: Allows the app to list security playbooks and read, create, update, and delete generated playbooks on behalf of the signed-in user.
- ID: 2d15215e-efc2-4124-b375-19b99ba0addf
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/automation/playbooks` | beta | Application, Delegated |  | AutomationPlaybooks.Read.All (Application) |  |
| POST | `/security/automation/playbooks` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/automation/playbooks/{id}` | beta | Application, Delegated |  | AutomationPlaybooks.Read.All (Application) |  |
| PATCH | `/security/automation/playbooks/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/security/automation/playbooks/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/security/automation/playbooks/{id}/executions` | beta | Application, Delegated |  | AutomationPlaybooks.ReadWriteExecutions.All (Application) |  |
| GET | `/security/automation/playbooks/{id}/executions/{id}` | beta | Application, Delegated |  | AutomationPlaybooks.ReadExecutions.All (Application) |  |

## Data it exposes

- [playbook](https://learn.microsoft.com/graph/api/resources/security-automation-playbook?view=graph-rest-1.0)
- [playbookExecution](https://learn.microsoft.com/graph/api/resources/security-automation-playbookexecution?view=graph-rest-1.0)
- [playbookExecutionTarget](https://learn.microsoft.com/graph/api/resources/security-automation-playbookexecutiontarget?view=graph-rest-1.0)
