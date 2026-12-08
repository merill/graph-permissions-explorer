# Sites.Create.All

> Allow the application to create site collections on behalf of the signed in user. Upon creation the application will be granted Sites.Selected(delegated) + FullControl to the newly created site.

Source: https://graphpermissions.merill.net/permission/Sites.Create.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Create Site Collections without a signed in user.
- Description: Allow the application to create site collections without a signed in user. Upon creation the application will be granted Sites.Selected(application) + FullControl to the newly created site.
- ID: 80819dd8-2b3b-4551-a1ad-2700fc44f533
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Create Site Collections, on behalf of the signed-in user
- Description: Allow the application to create site collections on behalf of the signed in user. Upon creation the application will be granted Sites.Selected(delegated) + FullControl to the newly created site.
- ID: 0e2e68e1-3f32-4e10-9281-f749e097fcbe
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/sites` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/sites/getOperationStatus(operationId='{id}')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSiteOperationStatus |

## Data it exposes

- [BaseItem](https://learn.microsoft.com/graph/api/resources/baseitem?view=graph-rest-1.0)
- [identityInput](https://learn.microsoft.com/graph/api/resources/identityinput?view=graph-rest-1.0)
- [richLongRunningOperation](https://learn.microsoft.com/graph/api/resources/richlongrunningoperation?view=graph-rest-1.0)
- [site](https://learn.microsoft.com/graph/api/resources/site?view=graph-rest-1.0)
