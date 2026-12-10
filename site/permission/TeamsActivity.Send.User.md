# TeamsActivity.Send.User

> 

Source: https://graphpermissions.merill.net/permission/TeamsActivity.Send.User.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)


## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/teamwork/sendActivityNotificationToRecipients` | v1.0, beta | Application | Application |  | Send-MgTeamworkActivityNotificationToRecipient, Send-MgBetaTeamworkActivityNotificationToRecipient |
| POST | `/users/{id}/teamwork/markActivityNotificationChainAsInactionable` | v1.0, beta | Application | Application |  |  |
| POST | `/users/{id}/teamwork/recallActivityNotificationChainForRecipient` | v1.0, beta | Application | Application |  |  |
| POST | `/users/{id}/teamwork/sendActivityNotification` | v1.0, beta | Application | Application |  | Send-MgUserTeamworkActivityNotification, Send-MgBetaUserTeamworkActivityNotification |

## Data it exposes

- [aadUserNotificationRecipient](https://learn.microsoft.com/graph/api/resources/aadusernotificationrecipient?view=graph-rest-1.0)
- [itemBody](https://learn.microsoft.com/graph/api/resources/itembody?view=graph-rest-1.0)
- [keyValuePair](https://learn.microsoft.com/graph/api/resources/keyvaluepair?view=graph-rest-1.0)
- [teamsAppInstallation](https://learn.microsoft.com/graph/api/resources/teamsappinstallation?view=graph-rest-1.0)
- [teamsCatalogApp](https://learn.microsoft.com/graph/api/resources/teamscatalogapp?view=graph-rest-1.0)
- [teamworkActivityTopic](https://learn.microsoft.com/graph/api/resources/teamworkactivitytopic?view=graph-rest-1.0)
- [teamworkNotificationRecipient](https://learn.microsoft.com/graph/api/resources/teamworknotificationrecipient?view=graph-rest-1.0)
