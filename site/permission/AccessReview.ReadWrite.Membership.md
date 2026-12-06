# AccessReview.ReadWrite.Membership

> Allows the app to read, update, delete and perform actions on access reviews, reviewers, decisions and settings for group and app memberships that the signed-in user has access to in the organization.

Source: https://graphpermissions.merill.net/permission/AccessReview.ReadWrite.Membership.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Manage access reviews for group and app memberships
- Description: Allows the app to read, update, delete and perform actions on access reviews, reviewers, decisions and settings in the organization for group and app memberships, without a signed-in user.
- ID: 18228521-a591-40f1-b215-5fad4488c117
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Manage access reviews for group and app memberships
- Description: Allows the app to read, update, delete and perform actions on access reviews, reviewers, decisions and settings for group and app memberships that the signed-in user has access to in the organization.
- ID: 5af8c3f5-baca-439a-97b0-ea58a435e269
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (14)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/accessReviews` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaAccessReview |
| GET | `/accessReviews?$filter=businessFlowTemplateIdeq{id}&$top={id}&$skip=0` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAccessReview |
| GET | `/accessReviews/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAccessReview |
| PATCH | `/accessReviews/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaAccessReview |
| DELETE | `/accessReviews/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaAccessReview |
| POST | `/accessReviews/{id}/applyDecisions` | beta | Application, Delegated | Application, Delegated |  | Add-MgBetaAccessReviewDecision |
| GET | `/accessReviews/{id}/decisions` | beta | Application, Delegated |  | AccessReview.Read.All (Application) | Get-MgBetaAccessReviewDecision |
| GET | `/accessReviews/{id}/myDecisions` | beta | Delegated |  | AccessReview.Read.All (Delegated) | Get-MgBetaAccessReviewMyDecision |
| POST | `/accessReviews/{id}/resetDecisions` | beta | Application, Delegated | Application, Delegated |  | Reset-MgBetaAccessReviewDecision |
| GET | `/accessReviews/{id}/reviewers` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAccessReviewReviewer |
| POST | `/accessReviews/{id}/reviewers` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaAccessReviewReviewer |
| DELETE | `/accessReviews/{id}/reviewers/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaAccessReviewReviewer |
| POST | `/accessReviews/{id}/sendReminder` | beta | Application, Delegated | Application, Delegated |  | Send-MgBetaAccessReviewReminder |
| POST | `/accessReviews/{id}/stop` | beta | Application, Delegated | Application, Delegated |  | Stop-MgBetaAccessReview |

## Data it exposes

- [accessreview](https://learn.microsoft.com/graph/api/resources/accessreview?view=graph-rest-1.0)
- [accessreviewdecision](https://learn.microsoft.com/graph/api/resources/accessreviewdecision?view=graph-rest-1.0)
- [accessreviewrecurrencesettings](https://learn.microsoft.com/graph/api/resources/accessreviewrecurrencesettings?view=graph-rest-1.0)
- [accessreviews-root](https://learn.microsoft.com/graph/api/resources/accessreviews-root?view=graph-rest-1.0)
- [businessflowtemplate](https://learn.microsoft.com/graph/api/resources/businessflowtemplate?view=graph-rest-1.0)
- [identity](https://learn.microsoft.com/graph/api/resources/identity?view=graph-rest-1.0)
- [programcontrol](https://learn.microsoft.com/graph/api/resources/programcontrol?view=graph-rest-1.0)
- [userIdentity](https://learn.microsoft.com/graph/api/resources/useridentity?view=graph-rest-1.0)
