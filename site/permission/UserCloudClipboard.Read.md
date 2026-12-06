# UserCloudClipboard.Read

> Allows the app to read cloud clipboard data on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/UserCloudClipboard.Read.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: Read cloud clipboard items
- Description: Allows the app to read cloud clipboard data on behalf of the signed-in user.
- ID: 61e8a09a-087f-4e36-8c8c-1c77c5228017
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/cloudClipboard/items` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/me/cloudClipboard/items/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/cloudClipboard/items` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/cloudClipboard/items/{id}` | v1.0, beta | Delegated | Delegated |  |  |

## Data it exposes

- [cloudClipboardItem](https://learn.microsoft.com/graph/api/resources/cloudclipboarditem?view=graph-rest-1.0)
