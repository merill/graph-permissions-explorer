# Insights-UserMetric.Read.All

> Allows an app to read user metrics insights, such as daily and monthly active users, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Insights-UserMetric.Read.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read all user metrics insights
- Description: Allows an app to read all user metrics insights, such as daily and monthly active users, without a signed-in user.
- ID: 34cbd96c-d824-4755-90d3-1008ef47efc1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read user metrics insights
- Description: Allows an app to read user metrics insights, such as daily and monthly active users, on behalf of the signed-in user.
- ID: 7d249730-51a3-4180-8ec1-214f144f1bff
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (20)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/reports/userInsights/daily/activeUsers` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportUserInsightDailyActiveUser |
| GET | `/reports/userInsights/daily/authentications` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportUserInsightDailyAuthentication |
| GET | `/reports/userInsights/daily/mfaCompletions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportUserInsightDailyMfaCompletion |
| GET | `/reports/userinsights/daily/microsoft.graph.activeUsersBreakdown` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/userinsights/daily/microsoft.graph.inactiveUsers` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportUserInsightDailyInactiveUser |
| GET | `/reports/userinsights/daily/microsoft.graph.mfaTelecomFraud` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportUserInsightDailyMfaTelecomFraud |
| GET | `/reports/userinsights/daily/microsoft.graph.summary` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportUserInsightDailySummary |
| GET | `/reports/userInsights/daily/requests` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/userInsights/daily/signUps` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportUserInsightDailySignUp |
| GET | `/reports/userInsights/daily/userCount` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportUserInsightDailyUserCount |
| GET | `/reports/userInsights/monthly/activeUsers` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportUserInsightMonthlyActiveUser |
| GET | `/reports/userInsights/monthly/authentications` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportUserInsightMonthlyAuthentication |
| GET | `/reports/userInsights/monthly/mfaCompletions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportUserInsightMonthlyMfaCompletion |
| GET | `/reports/userinsights/monthly/microsoft.graph.activeUsersBreakdown` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/userinsights/monthly/microsoft.graph.inactiveUsers` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportUserInsightMonthlyInactiveUser |
| GET | `/reports/userinsights/monthly/microsoft.graph.mfaRegisteredUsers` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportUserInsightMonthlyMfaRegisteredUser |
| GET | `/reports/userInsights/monthly/requests` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportUserInsightMonthlyRequest |
| GET | `/reports/userInsights/monthly/signUps` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportUserInsightMonthlySignUp |
| GET | `/reports/userInsights/monthly/summary` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportUserInsightMonthlySummary |
| GET | `/userInsights/daily/summary` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [activeUsersMetric](https://learn.microsoft.com/graph/api/resources/activeusersmetric?view=graph-rest-1.0)
- [authenticationsMetric](https://learn.microsoft.com/graph/api/resources/authenticationsmetric?view=graph-rest-1.0)
- [insightSummary](https://learn.microsoft.com/graph/api/resources/insightsummary?view=graph-rest-1.0)
- [mfaCompletionMetric](https://learn.microsoft.com/graph/api/resources/mfacompletionmetric?view=graph-rest-1.0)
- [userCountMetric](https://learn.microsoft.com/graph/api/resources/usercountmetric?view=graph-rest-1.0)
- [userRequestsMetric](https://learn.microsoft.com/graph/api/resources/userrequestsmetric?view=graph-rest-1.0)
- [userSignUpMetric](https://learn.microsoft.com/graph/api/resources/usersignupmetric?view=graph-rest-1.0)
