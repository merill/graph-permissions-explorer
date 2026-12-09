# TeamsActivity.Send.Group

> 

Source: https://graphpermissions.merill.net/permission/TeamsActivity.Send.Group.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)


## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/teams/{id}/markActivityNotificationChainAsInactionable` | v1.0, beta | Application | Application |  |  |
| POST | `/teams/{id}/recallActivityNotificationChainForRecipient` | v1.0, beta | Application | Application |  |  |
| POST | `/teams/{id}/sendActivityNotification` | v1.0, beta | Application | Application |  | Send-MgTeamActivityNotification, Send-MgBetaTeamActivityNotification |

## Data it exposes

- [aadUserNotificationRecipient](https://learn.microsoft.com/graph/api/resources/aadusernotificationrecipient?view=graph-rest-1.0)
- [channel](https://learn.microsoft.com/graph/api/resources/channel?view=graph-rest-1.0)
- [channelMembersNotificationRecipient](https://learn.microsoft.com/graph/api/resources/channelmembersnotificationrecipient?view=graph-rest-1.0)
- [chatMessage](https://learn.microsoft.com/graph/api/resources/chatmessage?view=graph-rest-1.0)
- [itemBody](https://learn.microsoft.com/graph/api/resources/itembody?view=graph-rest-1.0)
- [keyValuePair](https://learn.microsoft.com/graph/api/resources/keyvaluepair?view=graph-rest-1.0)
- [team](https://learn.microsoft.com/graph/api/resources/team?view=graph-rest-1.0)
- [teamMembersNotificationRecipient](https://learn.microsoft.com/graph/api/resources/teammembersnotificationrecipient?view=graph-rest-1.0)
- [teamsTab](https://learn.microsoft.com/graph/api/resources/teamstab?view=graph-rest-1.0)
- [teamworkActivityTopic](https://learn.microsoft.com/graph/api/resources/teamworkactivitytopic?view=graph-rest-1.0)
- [teamworkNotificationRecipient](https://learn.microsoft.com/graph/api/resources/teamworknotificationrecipient?view=graph-rest-1.0)
