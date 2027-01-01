# AutomationPlaybooks.Read.All

> Allows the app to list security playbooks and read generated playbook content, including scripts, tests, and documentation, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AutomationPlaybooks.Read.All.html
Last changed: 2026-12-08 (new permission)
Data checked: 2027-01-01

## Permission types

### Application

- Display name: Read all security playbooks
- Description: Allows the app to list security playbooks and read generated playbook content, including scripts, tests, and documentation, without a signed-in user.
- ID: 8012c0bf-6eef-49e9-b0a1-1b81d5c9e4af
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

### Delegated

- Display name: Read all security playbooks
- Description: Allows the app to list security playbooks and read generated playbook content, including scripts, tests, and documentation, on behalf of the signed-in user.
- ID: cd3a6f00-4fd3-48cf-b34f-062544061c82
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/automation/playbooks` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/automation/playbooks/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [playbook](https://learn.microsoft.com/graph/api/resources/security-automation-playbook?view=graph-rest-1.0)
