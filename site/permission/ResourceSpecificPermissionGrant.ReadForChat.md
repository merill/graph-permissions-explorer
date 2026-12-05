# ResourceSpecificPermissionGrant.ReadForChat

> Allows the app to read the resource specific permissions granted on the chat, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ResourceSpecificPermissionGrant.ReadForChat.html
Data checked: 2026-12-05

## Permission types


### Delegated

- Display name: Read resource specific permissions granted on a chat
- Description: Allows the app to read the resource specific permissions granted on the chat, on behalf of the signed-in user.
- ID: cb530fca-534b-4e72-aa74-bca7e8bbd06f
- Admin consent required: Yes
- Microsoft privilege level: unknown

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/chats/{id}/permissionGrants` | beta | Delegated | Delegated |  | Get-MgBetaChatPermissionGrant |

## Data it exposes

- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [resourceSpecificPermissionGrant](https://learn.microsoft.com/graph/api/resources/resourcespecificpermissiongrant?view=graph-rest-1.0)
