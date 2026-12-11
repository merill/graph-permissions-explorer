# ChannelMember.ReadWrite

> 

Source: https://graphpermissions.merill.net/permission/ChannelMember.ReadWrite.html
Data checked: 2026-12-11

## Permission types


### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/chats/{id}/members/{id}` | v1.0 | Delegated |  | Chat.ReadBasic (Delegated) | Get-MgChatMember |
| GET | `/teams/{id}/channels/{id}/members/{id}` | v1.0 | Delegated |  | ChannelMember.Read.All (Delegated) |  |

## Data it exposes

- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [chatMessage](https://learn.microsoft.com/graph/api/resources/chatmessage?view=graph-rest-1.0)
- [conversationMember](https://learn.microsoft.com/graph/api/resources/conversationmember?view=graph-rest-1.0)
