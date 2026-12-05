# ChannelMessage.Send

> Allows an app to send channel messages in Microsoft Teams, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ChannelMessage.Send.html
Data checked: 2026-12-05

## Permission types


### Delegated

- Display name: Send channel messages
- Description: Allows an app to send channel messages in Microsoft Teams, on behalf of the signed-in user.
- ID: ebf0f66e-9fb1-49e4-a278-222f76911cf4
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/teams/{id}/channels/{id}/messages` | v1.0, beta | Delegated | Delegated |  | New-MgTeamChannelMessage, New-MgBetaTeamChannelMessage |
| POST | `/teams/{id}/channels/{id}/messages/{id}/replies` | v1.0, beta | Delegated | Delegated |  | New-MgTeamChannelMessageReply, New-MgBetaTeamChannelMessageReply |
| POST | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}/setReaction` | v1.0, beta | Delegated | Delegated |  | Set-MgTeamChannelMessageReplyReaction, Set-MgBetaTeamChannelMessageReplyReaction |
| POST | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}/unsetReaction` | v1.0, beta | Delegated | Delegated |  | Clear-MgTeamChannelMessageReplyReaction, Clear-MgBetaTeamChannelMessageReplyReaction |
| POST | `/teams/{id}/channels/{id}/messages/{id}/setReaction` | v1.0, beta | Delegated | Delegated |  | Set-MgTeamChannelMessageReaction, Set-MgBetaTeamChannelMessageReaction |
| POST | `/teams/{id}/channels/{id}/messages/{id}/unsetReaction` | v1.0, beta | Delegated | Delegated |  | Clear-MgTeamChannelMessageReaction, Clear-MgBetaTeamChannelMessageReaction |

## Data it exposes

- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [chatMessage](https://learn.microsoft.com/graph/api/resources/chatmessage?view=graph-rest-1.0)
