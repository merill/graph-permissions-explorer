# ResourceSpecificPermissionGrant.ReadForChat.All

> Allows the app to read the resource specific permissions granted on the chat without a signed-in user.

Source: https://graphpermissions.merill.net/permission/ResourceSpecificPermissionGrant.ReadForChat.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read resource specific permissions granted on a chat
- Description: Allows the app to read the resource specific permissions granted on the chat without a signed-in user.
- ID: 2ff643d8-43e4-4a9b-88c1-86cb4a4b4c2f
- Admin consent required: Yes
- Microsoft privilege level: unknown


## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/chats/{id}/permissionGrants` | beta | Application |  | TeamsAppInstallation.Read.Chat (Application) | Get-MgBetaChatPermissionGrant |

## Data it exposes

- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [resourceSpecificPermissionGrant](https://learn.microsoft.com/graph/api/resources/resourcespecificpermissiongrant?view=graph-rest-1.0)
