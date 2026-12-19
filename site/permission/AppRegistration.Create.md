# AppRegistration.Create

> Allows the app to create new registrations for applications on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AppRegistration.Create.html
Data checked: 2026-12-19

## Permission types

### Application

- Display name: Register new applications
- Description: Allows the app to create new registrations for applications without a signed-in user.
- ID: 080b5a9f-6dee-4e28-963e-5f258cc23d1d
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Register new applications
- Description: Allows the app to create new registrations for applications on behalf of the signed-in user.
- ID: b6401655-48ed-42aa-a4a5-298795b1e984
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/applications` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgApplication, New-MgBetaApplication |

## Data it exposes

- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
