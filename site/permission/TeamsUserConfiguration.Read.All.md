# TeamsUserConfiguration.Read.All

> Allows the app to read your tenant's user configurations on behalf of the signed-in admin user. User configuration may include attributes related to user, such as telephone number, assigned policies, etc.

Source: https://graphpermissions.merill.net/permission/TeamsUserConfiguration.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read Teams user configurations
- Description: Allows the app to read your tenant's user configurations, without a signed-in user. User configuration may include attributes related to user, such as telephone number, assigned policies, etc.
- ID: a91eadaf-2c3c-4362-908b-fb172d208fc6
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Teams user configurations
- Description: Allows the app to read your tenant's user configurations on behalf of the signed-in admin user. User configuration may include attributes related to user, such as telephone number, assigned policies, etc.
- ID: 5c469ce4-dab5-4afd-b9de-14f1ba4004a7
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/teams/userConfigurations` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/teams/userConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/teams/userConfigurations/{id}/user` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [teamsUserConfiguration](https://learn.microsoft.com/graph/api/resources/teamsadministration-teamsuserconfiguration?view=graph-rest-1.0)
