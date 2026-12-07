# AccessReview.Read.All

> Allows the app to read access reviews, reviewers, decisions and settings that the signed-in user has access to in the organization.

Source: https://graphpermissions.merill.net/permission/AccessReview.Read.All.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read all access reviews
- Description: Allows the app to read access reviews, reviewers, decisions and settings in the organization, without a signed-in user.
- ID: d07a8cc0-3d51-4b77-b3b0-32704d1f69fa
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all access reviews that user can access
- Description: Allows the app to read access reviews, reviewers, decisions and settings that the signed-in user has access to in the organization.
- ID: ebfcd32b-babb-40f4-a14b-42706e83bd28
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (45)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/accessReviews?$filter=businessFlowTemplateIdeq{id}&$top={id}&$skip=0` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAccessReview |
| GET | `/accessReviews/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAccessReview |
| GET | `/accessReviews/{id}/decisions` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAccessReviewDecision |
| GET | `/accessReviews/{id}/myDecisions` | beta | Delegated | Delegated |  | Get-MgBetaAccessReviewMyDecision |
| GET | `/accessReviews/{id}/reviewers` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAccessReviewReviewer |
| POST | `/identityGovernance/accessReviews/decisions/filterByCurrentUser(on='reviewer')/recordAllDecisions` | beta | Application, Delegated | Delegated | AccessReview.ReadWrite.All (Application) |  |
| GET | `/identityGovernance/accessReviews/definitions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewDefinition, Get-MgBetaIdentityGovernanceAccessReviewDefinition |
| GET | `/identityGovernance/accessReviews/definitions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewDefinition, Get-MgBetaIdentityGovernanceAccessReviewDefinition |
| GET | `/identityGovernance/accessReviews/definitions/{id}/instances` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewDefinitionInstance, Get-MgBetaIdentityGovernanceAccessReviewDefinitionInstance |
| GET | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewDefinitionInstance, Get-MgBetaIdentityGovernanceAccessReviewDefinitionInstance |
| GET | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/contactedReviewers` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewDefinitionInstanceContactedReviewer, Get-MgBetaIdentityGovernanceAccessReviewDefinitionInstanceContactedReviewer |
| GET | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/decisions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewDefinitionInstanceDecision, Get-MgBetaIdentityGovernanceAccessReviewDefinitionInstanceDecision |
| GET | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/decisions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewDefinitionInstanceDecision, Get-MgBetaIdentityGovernanceAccessReviewDefinitionInstanceDecision |
| GET | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/decisions/filterByCurrentUser(on='reviewer')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgFilterIdentityGovernanceAccessReviewDefinitionInstanceDecisionByCurrentUser, Invoke-MgBetaFilterIdentityGovernanceAccessReviewDefinitionInstanceDecisionByCurrentUser |
| GET | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/stages` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewDefinitionInstanceStage, Get-MgBetaIdentityGovernanceAccessReviewDefinitionInstanceStage |
| GET | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/stages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewDefinitionInstanceStage, Get-MgBetaIdentityGovernanceAccessReviewDefinitionInstanceStage |
| GET | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/stages/{id}/decisions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewDefinitionInstanceStageDecision, Get-MgBetaIdentityGovernanceAccessReviewDefinitionInstanceStageDecision |
| GET | `/identitygovernance/accessreviews/definitions/{id}/instances/{id}/stages/{id}/decisions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewDefinitionInstanceStageDecision, Get-MgBetaIdentityGovernanceAccessReviewDefinitionInstanceStageDecision |
| GET | `/identitygovernance/accessreviews/definitions/{id}/instances/{id}/stages/{id}/decisions/filterbycurrentuser(on={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgFilterIdentityGovernanceAccessReviewDefinitionInstanceStageDecisionByCurrentUser, Invoke-MgBetaFilterIdentityGovernanceAccessReviewDefinitionInstanceStageDecisionByCurrentUser |
| GET | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/stages/filterByCurrentUser(on='reviewer')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgFilterIdentityGovernanceAccessReviewDefinitionInstanceStageByCurrentUser, Invoke-MgBetaFilterIdentityGovernanceAccessReviewDefinitionInstanceStageByCurrentUser |
| GET | `/identityGovernance/accessReviews/definitions/{id}/instances/filterByCurrentUser(on='reviewer')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgFilterIdentityGovernanceAccessReviewDefinitionInstanceByCurrentUser, Invoke-MgBetaFilterIdentityGovernanceAccessReviewDefinitionInstanceByCurrentUser |
| GET | `/identityGovernance/accessReviews/definitions/filterByCurrentUser(on='reviewer')` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgFilterIdentityGovernanceAccessReviewDefinitionByCurrentUser, Invoke-MgBetaFilterIdentityGovernanceAccessReviewDefinitionByCurrentUser |
| GET | `/identityGovernance/accessReviews/unified/definitions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewUnifiedDefinition, Get-MgBetaIdentityGovernanceAccessReviewUnifiedDefinition |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewUnifiedDefinition, Get-MgBetaIdentityGovernanceAccessReviewUnifiedDefinition |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstance, Get-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstance |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstance, Get-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstance |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/contactedreviewers` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstanceContactedReviewer, Get-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstanceContactedReviewer |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/decisions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstanceDecision, Get-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstanceDecision |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/decisions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstanceDecision, Get-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstanceDecision |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/decisions/filterbycurrentuser(on={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgFilterIdentityGovernanceAccessReviewUnifiedDefinitionInstanceDecisionByCurrentUser, Invoke-MgBetaFilterIdentityGovernanceAccessReviewUnifiedDefinitionInstanceDecisionByCurrentUser |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/reports` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/reports/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/reports/{id}/content` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/stages` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStage, Get-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStage |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/stages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStage, Get-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStage |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/stages/{id}/decisions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStageDecision, Get-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStageDecision |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/stages/{id}/decisions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStageDecision, Get-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStageDecision |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/stages/{id}/decisions/filterbycurrentuser(on={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgFilterIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStageDecisionByCurrentUser, Invoke-MgBetaFilterIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStageDecisionByCurrentUser |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/stages/filterbycurrentuser(on={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgFilterIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStageByCurrentUser, Invoke-MgBetaFilterIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStageByCurrentUser |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/filterbycurrentuser(on={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgFilterIdentityGovernanceAccessReviewUnifiedDefinitionInstanceByCurrentUser, Invoke-MgBetaFilterIdentityGovernanceAccessReviewUnifiedDefinitionInstanceByCurrentUser |
| GET | `/identitygovernance/accessreviews/unified/definitions/filterbycurrentuser(on={id})` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgFilterIdentityGovernanceAccessReviewUnifiedDefinitionByCurrentUser, Invoke-MgBetaFilterIdentityGovernanceAccessReviewUnifiedDefinitionByCurrentUser |
| GET | `/me/pendingAccessReviewInstances` | beta | Delegated | Delegated |  |  |
| GET | `/me/pendingAccessReviewInstances/{id}/decisions` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/pendingaccessreviewinstances` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/pendingaccessreviewinstances/{id}/decisions` | beta | Delegated | Delegated |  |  |

## Data it exposes

- [accessreview](https://learn.microsoft.com/graph/api/resources/accessreview?view=graph-rest-1.0)
- [accessreviewdecision](https://learn.microsoft.com/graph/api/resources/accessreviewdecision?view=graph-rest-1.0)
- [accessReviewInstance](https://learn.microsoft.com/graph/api/resources/accessreviewinstance?view=graph-rest-1.0)
- [accessReviewInstanceDecisionItem](https://learn.microsoft.com/graph/api/resources/accessreviewinstancedecisionitem?view=graph-rest-1.0)
- [accessReviewReviewer](https://learn.microsoft.com/graph/api/resources/accessreviewreviewer?view=graph-rest-1.0)
- [accessreviews-root](https://learn.microsoft.com/graph/api/resources/accessreviews-root?view=graph-rest-1.0)
- [accessReviewScheduleDefinition](https://learn.microsoft.com/graph/api/resources/accessreviewscheduledefinition?view=graph-rest-1.0)
- [accessReviewScheduleSettings](https://learn.microsoft.com/graph/api/resources/accessreviewschedulesettings?view=graph-rest-1.0)
- [accessReviewStage](https://learn.microsoft.com/graph/api/resources/accessreviewstage?view=graph-rest-1.0)
- [businessflowtemplate](https://learn.microsoft.com/graph/api/resources/businessflowtemplate?view=graph-rest-1.0)
- [unifiedRoot](https://learn.microsoft.com/graph/api/resources/unifiedroot?view=graph-rest-1.0)
- [userIdentity](https://learn.microsoft.com/graph/api/resources/useridentity?view=graph-rest-1.0)
