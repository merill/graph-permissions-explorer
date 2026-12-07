# TeamsActivity.Send

> Allows the app to create new notifications in users' teamwork activity feeds on behalf of the signed in user. These notifications may not be discoverable or be held or governed by compliance policies.

Source: https://graphpermissions.merill.net/permission/TeamsActivity.Send.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Send a teamwork activity to any user
- Description: Allows the app to create new notifications in users' teamwork activity feeds without a signed in user. These notifications may not be discoverable or be held or governed by compliance policies.
- ID: a267235f-af13-44dc-8385-c1dc93023186
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Send a teamwork activity as the user
- Description: Allows the app to create new notifications in users' teamwork activity feeds on behalf of the signed in user. These notifications may not be discoverable or be held or governed by compliance policies.
- ID: 7ab1d787-bae7-4d5d-8db6-37ea32df9186
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (11)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/chats/{id}/markActivityNotificationChainAsInactionable` | v1.0, beta | Application, Delegated | Delegated | TeamsActivity.Send.Chat (Application) |  |
| POST | `/chats/{id}/recallActivityNotificationChainForRecipient` | v1.0, beta | Application, Delegated | Delegated | TeamsActivity.Send.Chat (Application) |  |
| POST | `/chats/{id}/sendActivityNotification` | v1.0, beta | Application, Delegated | Delegated | TeamsActivity.Send.Chat (Application) | Send-MgChatActivityNotification, Send-MgBetaChatActivityNotification |
| POST | `/teams/{id}/markActivityNotificationChainAsInactionable` | v1.0, beta | Application, Delegated | Delegated | TeamsActivity.Send.Group (Application) |  |
| POST | `/teams/{id}/recallActivityNotificationChainForRecipient` | v1.0, beta | Application, Delegated | Delegated | TeamsActivity.Send.Group (Application) |  |
| POST | `/teams/{id}/sendActivityNotification` | v1.0, beta | Application, Delegated | Delegated | TeamsActivity.Send.Group (Application) | Send-MgTeamActivityNotification, Send-MgBetaTeamActivityNotification |
| GET | `/teamwork/activityNotificationOperations/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/teamwork/sendActivityNotificationToRecipients` | v1.0, beta | Application, Delegated | Delegated | TeamsActivity.Send.User (Application) | Send-MgTeamworkActivityNotificationToRecipient, Send-MgBetaTeamworkActivityNotificationToRecipient |
| POST | `/users/{id}/teamwork/markActivityNotificationChainAsInactionable` | v1.0, beta | Application, Delegated | Delegated | TeamsActivity.Send.User (Application) |  |
| POST | `/users/{id}/teamwork/recallActivityNotificationChainForRecipient` | v1.0, beta | Application, Delegated | Delegated | TeamsActivity.Send.User (Application) |  |
| POST | `/users/{id}/teamwork/sendActivityNotification` | v1.0, beta | Application, Delegated | Delegated | TeamsActivity.Send.User (Application) | Send-MgUserTeamworkActivityNotification, Send-MgBetaUserTeamworkActivityNotification |

## Data it exposes

- [aadUserNotificationRecipient](https://learn.microsoft.com/graph/api/resources/aadusernotificationrecipient?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [channelMembersNotificationRecipient](https://learn.microsoft.com/graph/api/resources/channelmembersnotificationrecipient?view=graph-rest-1.0)
- [chat](https://learn.microsoft.com/graph/api/resources/chat?view=graph-rest-1.0)
- [chatMembersNotificationRecipient](https://learn.microsoft.com/graph/api/resources/chatmembersnotificationrecipient?view=graph-rest-1.0)
- [chatMessage](https://learn.microsoft.com/graph/api/resources/chatmessage?view=graph-rest-1.0)
- [itemBody](https://learn.microsoft.com/graph/api/resources/itembody?view=graph-rest-1.0)
- [keyValuePair](https://learn.microsoft.com/graph/api/resources/keyvaluepair?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamMembersNotificationRecipient](https://learn.microsoft.com/graph/api/resources/teammembersnotificationrecipient?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamsCatalogApp](https://learn.microsoft.com/graph/api/resources/teamscatalogapp?view=graph-rest-1.0)
- [teamsTab](https://learn.microsoft.com/graph/api/resources/teamstab?view=graph-rest-1.0)
- [teamworkActivityTopic](https://learn.microsoft.com/graph/api/resources/teamworkactivitytopic?view=graph-rest-1.0)
- [teamworkNotificationRecipient](https://learn.microsoft.com/graph/api/resources/teamworknotificationrecipient?view=graph-rest-1.0)
