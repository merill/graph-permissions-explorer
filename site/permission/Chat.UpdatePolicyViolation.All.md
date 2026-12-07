# Chat.UpdatePolicyViolation.All

> Allows the app to update Microsoft Teams 1-to-1 or group chat messages by patching a set of Data Loss Prevention (DLP) policy violation properties to handle the output of DLP processing.

Source: https://graphpermissions.merill.net/permission/Chat.UpdatePolicyViolation.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Flag chat messages for violating policy
- Description: Allows the app to update Microsoft Teams 1-to-1 or group chat messages by patching a set of Data Loss Prevention (DLP) policy violation properties to handle the output of DLP processing.
- ID: 7e847308-e030-4183-9899-5235d7270f58
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| PATCH | `/chats/{id}/messages/{id}` | v1.0, beta | Application | Application |  | Update-MgChatMessage, Update-MgBetaChatMessage |
| PATCH | `/chats/{id}/messages/{id}/replies/{id}` | v1.0, beta | Application | Application |  | Update-MgChatMessageReply, Update-MgBetaChatMessageReply |
| PATCH | `/teams/(team-id)/channels/{id}/messages/{id}` | v1.0, beta | Application | Application |  |  |
| PATCH | `/teams/(team-id)/channels/{id}/messages/{id}/replies/{id}` | v1.0, beta | Application | Application |  |  |
