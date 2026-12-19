# CopilotPackages.ReadWrite.All

> Allows the user to read and update the packages information

Source: https://graphpermissions.merill.net/permission/CopilotPackages.ReadWrite.All.html
Last changed: 2026-12-16 (6 APIs added)
Data checked: 2026-12-19

## Permission types

### Application

- Display name: Read and update all packages information
- Description: Allows the app to read and update packages information without a signed-in user.
- ID: ed31732f-9495-47ed-ba3b-4ed0948c1c64
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and update all packages information
- Description: Allows the user to read and update the packages information
- ID: e9c5fd18-ac15-43dd-9f5c-6f9611dd5604
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (19)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/copilot/admin/catalog/packages` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/copilot/admin/catalog/packages` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/admin/catalog/packages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/copilot/admin/catalog/packages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/copilot/admin/catalog/packages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/copilot/admin/catalog/packages/{id}/activate` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/copilot/admin/catalog/packages/{id}/approve` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/copilot/admin/catalog/packages/{id}/block` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/copilot/admin/catalog/packages/{id}/publish` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/copilot/admin/catalog/packages/{id}/reassign` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/copilot/admin/catalog/packages/{id}/reject` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/copilot/admin/catalog/packages/{id}/restore` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/copilot/admin/catalog/packages/{id}/unblock` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/copilot/admin/catalog/packages/{id}/update` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/admin/catalog/policyTemplates` | v1.0, beta | Application, Delegated |  | CopilotPackages.Read.All (Application) |  |
| GET | `/copilot/admin/catalog/policyTemplates/{id}` | v1.0, beta | Application, Delegated |  | CopilotPackages.Read.All (Application) |  |
| PATCH | `/copilot/admin/catalog/policyTemplates/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/copilot/admin/catalog/policyTemplates/{id}/copy` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/copilot/admin/catalog/policyTemplates/{id}/policyDefinitions` | v1.0, beta | Application, Delegated |  | CopilotPackages.Read.All (Application) |  |
