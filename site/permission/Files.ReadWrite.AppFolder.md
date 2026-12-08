# Files.ReadWrite.AppFolder

> (Preview) Allows the app to read, create, update and delete files in the application's folder.

Source: https://graphpermissions.merill.net/permission/Files.ReadWrite.AppFolder.html
Last changed: 2026-12-05 (10 APIs added)
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Have full access to the application's folder without a signed in user.
- Description: Allows the app to read, create, update and delete files in the application's folder without a signed in user.
- ID: b47b160b-1054-4efd-9ca0-e2f614696086
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Have full access to the application's folder (preview)
- Description: (Preview) Allows the app to read, create, update and delete files in the application's folder.
- ID: 8019c312-3263-48e6-825e-2b833497195b
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (38)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/drives/{id}/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/drives/{id}/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/drives/{id}/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/drives/{id}/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/drives/{id}/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/drives/{id}/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/groups/{id}/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/groups/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/groups/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/groups/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/drive/items/{id}/workbook/names/{id}` | beta | Delegated |  | Files.ReadWrite (Delegated) |  |
| DELETE | `/me/drive/items/{id}/workbook/worksheets/{id}/names/{id}` | beta | Delegated |  | Files.ReadWrite.Selected (Delegated) |  |
| DELETE | `/me/drive/root:/{id}:/workbook/names/{id}` | beta | Delegated |  | Files.ReadWrite (Delegated) |  |
| DELETE | `/me/drive/root:/{id}:/workbook/worksheets/{id}/names/{id}` | beta | Delegated |  | Files.ReadWrite.Selected (Delegated) |  |
| GET | `/me/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/me/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/me/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/sites/{id}/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/sites/{id}/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/sites/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/sites/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/sites/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/drive/items/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/drive/items/{id}/workbook/names/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite (Delegated) |  |
| DELETE | `/users/{id}/drive/items/{id}/workbook/worksheets/{id}/names/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.Selected (Delegated) |  |
| DELETE | `/users/{id}/drive/root:/{id}:/workbook/names/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite (Delegated) |  |
| DELETE | `/users/{id}/drive/root:/{id}:/workbook/worksheets/{id}/names/{id}` | v1.0, beta | Application, Delegated |  | Files.ReadWrite.Selected (Delegated) |  |
| GET | `/users/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [workbookNamedItem](https://learn.microsoft.com/graph/api/resources/workbooknameditem?view=graph-rest-1.0)
