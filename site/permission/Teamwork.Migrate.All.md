# Teamwork.Migrate.All

> Allows the app to create chat and channel messages, without a signed in user. The app specifies which user appears as the sender, and can backdate the message to appear as if it was sent long ago. The messages can be sent to any chat or channel in the organization.

Source: https://graphpermissions.merill.net/permission/Teamwork.Migrate.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Create chat and channel messages with anyone's identity and with any timestamp
- Description: Allows the app to create chat and channel messages, without a signed in user. The app specifies which user appears as the sender, and can backdate the message to appear as if it was sent long ago. The messages can be sent to any chat or channel in the organization.
- ID: dfb0dd15-61de-45b2-be36-d6a69fba3c79
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (31)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/chats/{id}/completeMigration` | v1.0, beta | Application | Application |  | Complete-MgChatMigration, Complete-MgBetaChatMigration |
| POST | `/chats/{id}/messages` | v1.0, beta | Application | Application |  | New-MgChatMessage, New-MgBetaChatMessage |
| PATCH | `/chats/{id}/messages/{id}` | v1.0, beta | Application |  | Chat.UpdatePolicyViolation.All (Application) | Update-MgChatMessage, Update-MgBetaChatMessage |
| POST | `/chats/{id}/messages/{id}/replies` | v1.0, beta | Application | Application |  | New-MgChatMessageReply, New-MgBetaChatMessageReply |
| PATCH | `/chats/{id}/messages/{id}/replies/{id}` | v1.0, beta | Application |  | Chat.UpdatePolicyViolation.All (Application) | Update-MgChatMessageReply, Update-MgBetaChatMessageReply |
| POST | `/chats/{id}/startMigration` | v1.0, beta | Application | Application |  | Start-MgChatMigration, Start-MgBetaChatMigration |
| POST | `/chats/{id}/unhideChatForAllUsers` | v1.0, beta | Application | Application |  |  |
| POST | `/me/teamwork/sections/{id}/items/reorder` | beta | Application |  | TeamworkSection.ReadWrite.All (Application) | Invoke-MgBetaReorderUserTeamworkSectionItem |
| POST | `/me/teamwork/sections/reorder` | beta | Application |  | TeamworkSection.ReadWrite.All (Application) | Invoke-MgBetaReorderUserTeamworkSection |
| POST | `/teams` | v1.0, beta | Application |  | Team.Create (Application) | New-MgTeam, New-MgBetaTeam |
| PATCH | `/teams/(team-id)/channels/{id}/messages/{id}` | beta | Application |  | Chat.UpdatePolicyViolation.All (Application) |  |
| PATCH | `/teams/(team-id)/channels/{id}/messages/{id}/replies/{id}` | beta | Application |  | Chat.UpdatePolicyViolation.All (Application) |  |
| POST | `/teams/{id}/channels` | v1.0, beta | Application |  | Channel.Create.Group (Application) | New-MgTeamChannel, New-MgBetaTeamChannel |
| POST | `/teams/{id}/channels/{id}/completeMigration` | v1.0, beta | Application | Application |  | Complete-MgTeamChannelMigration, Complete-MgBetaTeamChannelMigration |
| POST | `/teams/{id}/channels/{id}/messages` | v1.0, beta | Application | Application |  | New-MgTeamChannelMessage, New-MgBetaTeamChannelMessage |
| PATCH | `/teams/{id}/channels/{id}/messages/{id}` | v1.0, beta | Application |  | ChannelMessage.UpdatePolicyViolation.All (Application) | Update-MgTeamChannelMessage, Update-MgBetaTeamChannelMessage |
| POST | `/teams/{id}/channels/{id}/messages/{id}/replies` | v1.0, beta | Application | Application |  | New-MgTeamChannelMessageReply, New-MgBetaTeamChannelMessageReply |
| PATCH | `/teams/{id}/channels/{id}/messages/{id}/replies/{id}` | v1.0, beta | Application |  | ChannelMessage.UpdatePolicyViolation.All (Application) | Update-MgTeamChannelMessageReply, Update-MgBetaTeamChannelMessageReply |
| POST | `/teams/{id}/channels/{id}/startMigration` | v1.0, beta | Application | Application |  | Start-MgTeamChannelMigration, Start-MgBetaTeamChannelMigration |
| POST | `/teams/{id}/completeMigration` | v1.0, beta | Application | Application |  | Complete-MgTeamMigration, Complete-MgBetaTeamMigration |
| GET | `/teamwork/messaging/customEmojis` | beta | Application |  | TeamworkCustomEmoji.Read.All (Application) | Get-MgBetaTeamworkMessagingCustomEmoji |
| POST | `/teamwork/messaging/customEmojis` | beta | Application |  | TeamworkCustomEmoji.Create.All (Application) | New-MgBetaTeamworkMessagingCustomEmoji |
| POST | `/users/{id}/chats/{id}/messages/{id}/replies` | v1.0, beta | Application | Application |  | New-MgUserChatMessageReply, New-MgBetaUserChatMessageReply |
| POST | `/users/{id}/teamwork/sections` | beta | Application |  | TeamworkSection.ReadWrite.All (Application) | New-MgBetaUserTeamworkSection |
| PATCH | `/users/{id}/teamwork/sections/{id}` | beta | Application |  | TeamworkSection.ReadWrite.All (Application) | Update-MgBetaUserTeamworkSection |
| DELETE | `/users/{id}/teamwork/sections/{id}` | beta | Application |  | TeamworkSection.ReadWrite.All (Application) | Remove-MgBetaUserTeamworkSection |
| POST | `/users/{id}/teamwork/sections/{id}/items` | beta | Application |  | TeamworkSection.ReadWrite.All (Application) | New-MgBetaUserTeamworkSectionItem |
| DELETE | `/users/{id}/teamwork/sections/{id}/items/{id}` | beta | Application |  | TeamworkSection.ReadWrite.All (Application) | Remove-MgBetaUserTeamworkSectionItem |
| POST | `/users/{id}/teamwork/sections/{id}/items/{id}/move` | beta | Application |  | TeamworkSection.ReadWrite.All (Application) | Move-MgBetaUserTeamworkSectionItem |
| POST | `/users/{id}/teamwork/sections/{id}/items/reorder` | beta | Application |  | TeamworkSection.ReadWrite.All (Application) | Invoke-MgBetaReorderUserTeamworkSectionItem |
| POST | `/users/{id}/teamwork/sections/reorder` | beta | Application |  | TeamworkSection.ReadWrite.All (Application) | Invoke-MgBetaReorderUserTeamworkSection |

## Data it exposes

- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [chatMessage](https://learn.microsoft.com/graph/api/resources/chatmessage?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [sectionDisplayIcon](https://learn.microsoft.com/graph/api/resources/sectiondisplayicon?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamsAsyncOperation](https://learn.microsoft.com/graph/api/resources/teamsasyncoperation?view=graph-rest-1.0)
- [teamworkCustomEmoji](https://learn.microsoft.com/graph/api/resources/teamworkcustomemoji?view=graph-rest-1.0)
- [teamworkSection](https://learn.microsoft.com/graph/api/resources/teamworksection?view=graph-rest-1.0)
- [teamworkSectionItem](https://learn.microsoft.com/graph/api/resources/teamworksectionitem?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
- [userTeamwork](https://learn.microsoft.com/graph/api/resources/userteamwork?view=graph-rest-1.0)
