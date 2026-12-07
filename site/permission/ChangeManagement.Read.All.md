# ChangeManagement.Read.All

> Allows to read all Change Management items.

Source: https://graphpermissions.merill.net/permission/ChangeManagement.Read.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read Change Management items
- Description: Allows to read all Change Management items.
- ID: 418dae40-2b65-4819-900c-519a04e4d278
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

### Delegated

- Display name: Read Change Management items
- Description: Allows to read all Change Management items.
- ID: 4628dff5-c33e-4fde-b17a-b64e7acb1bed
- Admin consent required: No
- Microsoft privilege level: 1 (Low)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identity/productchanges` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/productchanges/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/productchanges/microsoft.graph.announcement` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/productchanges/microsoft.graph.announcement/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/productchanges/microsoft.graph.roadmap` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/productchanges/microsoft.graph.roadmap/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
