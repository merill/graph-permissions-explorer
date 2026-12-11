# Policy.Read.AuthFeatureToggle

> Allows the app to read your organization's feature toggle policy on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Policy.Read.AuthFeatureToggle.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read feature toggle policy
- Description: Allows the app to read your organization's feature toggle policy without a signed-in user.
- ID: e40cb444-6d43-4ec1-812c-7d2558b795a1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read your feature toggle policy
- Description: Allows the app to read your organization's feature toggle policy on behalf of the signed-in user.
- ID: 7507098b-7bae-49d4-9d50-5993a7ad2987
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/policies/authenticationFeatureTogglePolicy` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [authenticationFeatureTogglePolicy](https://learn.microsoft.com/graph/api/resources/authenticationfeaturetogglepolicy?view=graph-rest-1.0)
