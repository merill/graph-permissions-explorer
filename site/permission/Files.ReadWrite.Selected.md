# Files.ReadWrite.Selected

> (Preview) Allows the app to read and write files that the user selects. The app has access for several hours after the user selects a file.

Source: https://graphpermissions.merill.net/permission/Files.ReadWrite.Selected.html
Last changed: 2026-12-05 (10 APIs added)
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: Read and write files that the user selects (preview)
- Description: (Preview) Allows the app to read and write files that the user selects. The app has access for several hours after the user selects a file.
- ID: 17dde5bd-8c17-420f-a486-969730c1b827
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## Notes

The *Files.ReadWrite.Selected* delegated permission is only valid on work or school accounts and is only exposed for working with [Office 365 file handlers (v1.0)](https://docs.microsoft.com/previous-versions/office/office-365-api/). It should not be used for directly calling Microsoft Graph APIs.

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
| DELETE | `/me/drive/items/{id}/workbook/names/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/me/drive/items/{id}/workbook/worksheets/{id}/names/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/me/drive/root:/{id}:/workbook/names/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/me/drive/root:/{id}:/workbook/worksheets/{id}/names/{id}` | beta | Delegated | Delegated |  |  |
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
| DELETE | `/users/{id}/drive/items/{id}/workbook/names/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/drive/items/{id}/workbook/worksheets/{id}/names/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/drive/root:/{id}:/workbook/names/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/drive/root:/{id}:/workbook/worksheets/{id}/names/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/drive/root:/{id}/media/reactions` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [workbookNamedItem](https://learn.microsoft.com/graph/api/resources/workbooknameditem?view=graph-rest-1.0)
