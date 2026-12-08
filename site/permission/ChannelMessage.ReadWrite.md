# ChannelMessage.ReadWrite

> Allows the app to read and write channel messages, on behalf of the signed-in user. This doesn't allow the app to edit the policyViolation of a channel message.

Source: https://graphpermissions.merill.net/permission/ChannelMessage.ReadWrite.html
Data checked: 2026-12-08

## Permission types


### Delegated

- Display name: Read and write user channel messages
- Description: Allows the app to read and write channel messages, on behalf of the signed-in user. This doesn't allow the app to edit the policyViolation of a channel message.
- ID: 5922d31f-46c8-4404-9eaf-2117e390a8a4
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/teams/(team-id)/channels/{id}/messages/{id}` | v1.0 | Delegated | Delegated |  |  |
| PATCH | `/teams/(team-id)/channels/{id}/messages/{id}/replies/{id}` | v1.0 | Delegated | Delegated |  |  |
| POST | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}/softDelete` | v1.0 | Delegated | Delegated |  | Invoke-MgSoftTeamChannelMessageReplyDelete |
| POST | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}/undoSoftDelete` | v1.0 | Delegated | Delegated |  | Undo-MgTeamChannelMessageReplySoftDelete |
| POST | `/teams/{id}/channels/{id}/messages/{id}/softDelete` | v1.0 | Delegated | Delegated |  | Invoke-MgSoftTeamChannelMessageDelete |
| POST | `/teams/{id}/channels/{id}/messages/{id}/undoSoftDelete` | v1.0 | Delegated | Delegated |  | Undo-MgTeamChannelMessageSoftDelete |

## Data it exposes

- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [chatMessage](https://learn.microsoft.com/graph/api/resources/chatmessage?view=graph-rest-1.0)
