# Policy.ReadWrite.AuthFeatureToggle

> Allows the app to read and update your organization's feature toggle policy on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Policy.ReadWrite.AuthFeatureToggle.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write feature toggle policy
- Description: Allows the app to read and update your organization's feature toggle policy without a signed-in user.
- ID: 8001e13e-118d-41c3-b49b-23d85b97ce96
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write your feature toggle policy
- Description: Allows the app to read and update your organization's feature toggle policy on behalf of the signed-in user.
- ID: c0b02b42-c585-4b44-af20-171be09a05a7
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/policies/authenticationFeatureTogglePolicy` | beta | Application, Delegated |  | Policy.Read.AuthFeatureToggle (Application) |  |
| PATCH | `/policies/authenticationFeatureTogglePolicy` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [authenticationFeatureTogglePolicy](https://learn.microsoft.com/graph/api/resources/authenticationfeaturetogglepolicy?view=graph-rest-1.0)
