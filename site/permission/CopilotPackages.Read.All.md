# CopilotPackages.Read.All

> Allows the user to read the packages information

Source: https://graphpermissions.merill.net/permission/CopilotPackages.Read.All.html
Last changed: 2026-12-16 (3 APIs added)
Data checked: 2026-12-17

## Permission types

### Application

- Display name: Read all packages information
- Description: Allows the app to read packages information without a signed-in user.
- ID: 72f0655d-6228-4ddc-8e1b-164973b9213b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all packages information
- Description: Allows the user to read the packages information
- ID: a2dcfcb9-cbe8-4d42-812d-952e55cf7f3f
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/copilot/admin/catalog/packages` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/admin/catalog/packages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/admin/catalog/policyTemplates` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/admin/catalog/policyTemplates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/admin/catalog/policyTemplates/{id}/policyDefinitions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
