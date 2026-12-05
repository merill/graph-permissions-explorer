# AutomationRules.Read.All

> Allows the app to read all security automation rules and runs, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AutomationRules.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read all security automation rules and runs
- Description: Allows the app to read all security automation rules and runs, without a signed-in user.
- ID: d80433ba-c09b-4b88-a6bf-1082396453c1
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

### Delegated

- Display name: Read all security automation rules and runs
- Description: Allows the app to read all security automation rules and runs, on behalf of the signed-in user.
- ID: bca94595-72ec-4c72-9d5b-dd0161da49bb
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/automation/rules` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/automation/rules/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
