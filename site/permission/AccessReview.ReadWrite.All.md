# AccessReview.ReadWrite.All

> Allows the app to read, update, delete and perform actions on access reviews, reviewers, decisions and settings that the signed-in user has access to in the organization.

Source: https://graphpermissions.merill.net/permission/AccessReview.ReadWrite.All.html
Last changed: 2026-12-05 (4 APIs added)
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Manage all access reviews
- Description: Allows the app to read, update, delete and perform actions on access reviews, reviewers, decisions and settings in the organization, without a signed-in user.
- ID: ef5f7d5c-338f-44b0-86c3-351f46c8bb5f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Manage all access reviews that user can access
- Description: Allows the app to read, update, delete and perform actions on access reviews, reviewers, decisions and settings that the signed-in user has access to in the organization.
- ID: e4aa47b9-9a69-4109-82ed-36ec70d85ff1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (98)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/accessReviews` | beta | Delegated |  | AccessReview.ReadWrite.Membership (Delegated) | New-MgBetaAccessReview |
| GET | `/accessReviews?$filter=businessFlowTemplateIdeq{id}&$top={id}&$skip=0` | beta | Delegated |  | AccessReview.Read.All (Delegated) | Get-MgBetaAccessReview |
| GET | `/accessReviews/{id}` | beta | Delegated |  | AccessReview.Read.All (Delegated) | Get-MgBetaAccessReview |
| PATCH | `/accessReviews/{id}` | beta | Delegated |  | AccessReview.ReadWrite.Membership (Delegated) | Update-MgBetaAccessReview |
| DELETE | `/accessReviews/{id}` | beta | Delegated |  | AccessReview.ReadWrite.Membership (Delegated) | Remove-MgBetaAccessReview |
| POST | `/accessReviews/{id}/applyDecisions` | beta | Delegated |  | AccessReview.ReadWrite.Membership (Delegated) | Add-MgBetaAccessReviewDecision |
| GET | `/accessReviews/{id}/decisions` | beta | Delegated |  | AccessReview.Read.All (Delegated) | Get-MgBetaAccessReviewDecision |
| GET | `/accessReviews/{id}/myDecisions` | beta | Delegated |  | AccessReview.Read.All (Delegated) | Get-MgBetaAccessReviewMyDecision |
| POST | `/accessReviews/{id}/resetDecisions` | beta | Delegated |  | AccessReview.ReadWrite.Membership (Delegated) | Reset-MgBetaAccessReviewDecision |
| GET | `/accessReviews/{id}/reviewers` | beta | Delegated |  | AccessReview.Read.All (Delegated) | Get-MgBetaAccessReviewReviewer |
| POST | `/accessReviews/{id}/reviewers` | beta | Delegated |  | AccessReview.ReadWrite.Membership (Delegated) | New-MgBetaAccessReviewReviewer |
| DELETE | `/accessReviews/{id}/reviewers/{id}` | beta | Delegated |  | AccessReview.ReadWrite.Membership (Delegated) | Remove-MgBetaAccessReviewReviewer |
| POST | `/accessReviews/{id}/sendReminder` | beta | Delegated |  | AccessReview.ReadWrite.Membership (Delegated) | Send-MgBetaAccessReviewReminder |
| POST | `/accessReviews/{id}/stop` | beta | Delegated |  | AccessReview.ReadWrite.Membership (Delegated) | Stop-MgBetaAccessReview |
| POST | `/identityGovernance/accessReviews/decisions/filterByCurrentUser(on='reviewer')/recordAllDecisions` | beta | Application, Delegated | Application | AccessReview.Read.All (Delegated) |  |
| GET | `/identityGovernance/accessReviews/definitions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewDefinition, Get-MgBetaIdentityGovernanceAccessReviewDefinition |
| POST | `/identityGovernance/accessReviews/definitions` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityGovernanceAccessReviewDefinition, New-MgBetaIdentityGovernanceAccessReviewDefinition |
| GET | `/identityGovernance/accessReviews/definitions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewDefinition, Get-MgBetaIdentityGovernanceAccessReviewDefinition |
| PUT | `/identityGovernance/accessReviews/definitions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgIdentityGovernanceAccessReviewDefinition, Set-MgBetaIdentityGovernanceAccessReviewDefinition |
| DELETE | `/identityGovernance/accessReviews/definitions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgIdentityGovernanceAccessReviewDefinition, Remove-MgBetaIdentityGovernanceAccessReviewDefinition |
| GET | `/identityGovernance/accessReviews/definitions/{id}/instances` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) | Get-MgIdentityGovernanceAccessReviewDefinitionInstance, Get-MgBetaIdentityGovernanceAccessReviewDefinitionInstance |
| GET | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewDefinitionInstance, Get-MgBetaIdentityGovernanceAccessReviewDefinitionInstance |
| PUT | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/acceptRecommendations` | v1.0 | Delegated | Delegated |  | Invoke-MgAcceptIdentityGovernanceAccessReviewDefinitionInstanceRecommendation |
| POST | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/applyDecisions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Add-MgIdentityGovernanceAccessReviewDefinitionInstanceDecision, Add-MgBetaIdentityGovernanceAccessReviewDefinitionInstanceDecision |
| POST | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/batchRecordDecisions` | v1.0 | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/contactedReviewers` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) | Get-MgIdentityGovernanceAccessReviewDefinitionInstanceContactedReviewer, Get-MgBetaIdentityGovernanceAccessReviewDefinitionInstanceContactedReviewer |
| GET | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/decisions` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) | Get-MgIdentityGovernanceAccessReviewDefinitionInstanceDecision, Get-MgBetaIdentityGovernanceAccessReviewDefinitionInstanceDecision |
| GET | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/decisions/{id}` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) | Get-MgIdentityGovernanceAccessReviewDefinitionInstanceDecision, Get-MgBetaIdentityGovernanceAccessReviewDefinitionInstanceDecision |
| PATCH | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/decisions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgIdentityGovernanceAccessReviewDefinitionInstanceDecision, Update-MgBetaIdentityGovernanceAccessReviewDefinitionInstanceDecision |
| GET | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/decisions/filterByCurrentUser(on='reviewer')` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) | Invoke-MgFilterIdentityGovernanceAccessReviewDefinitionInstanceDecisionByCurrentUser, Invoke-MgBetaFilterIdentityGovernanceAccessReviewDefinitionInstanceDecisionByCurrentUser |
| POST | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/resetDecisions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Reset-MgIdentityGovernanceAccessReviewDefinitionInstanceDecision, Reset-MgBetaIdentityGovernanceAccessReviewDefinitionInstanceDecision |
| POST | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/sendReminder` | v1.0, beta | Application, Delegated | Application, Delegated |  | Send-MgIdentityGovernanceAccessReviewDefinitionInstanceReminder, Send-MgBetaIdentityGovernanceAccessReviewDefinitionInstanceReminder |
| GET | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/stages` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) | Get-MgIdentityGovernanceAccessReviewDefinitionInstanceStage, Get-MgBetaIdentityGovernanceAccessReviewDefinitionInstanceStage |
| GET | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/stages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewDefinitionInstanceStage, Get-MgBetaIdentityGovernanceAccessReviewDefinitionInstanceStage |
| PATCH | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/stages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgIdentityGovernanceAccessReviewDefinitionInstanceStage, Update-MgBetaIdentityGovernanceAccessReviewDefinitionInstanceStage |
| POST | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/stages/{id}/acceptRecommendations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgAcceptIdentityGovernanceAccessReviewDefinitionInstanceStageRecommendation, Invoke-MgBetaAcceptIdentityGovernanceAccessReviewDefinitionInstanceStageRecommendation |
| POST | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/stages/{id}/batchRecordDecisions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/stages/{id}/decisions` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) | Get-MgIdentityGovernanceAccessReviewDefinitionInstanceStageDecision, Get-MgBetaIdentityGovernanceAccessReviewDefinitionInstanceStageDecision |
| GET | `/identitygovernance/accessreviews/definitions/{id}/instances/{id}/stages/{id}/decisions/{id}` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) | Get-MgIdentityGovernanceAccessReviewDefinitionInstanceStageDecision, Get-MgBetaIdentityGovernanceAccessReviewDefinitionInstanceStageDecision |
| PATCH | `/identitygovernance/accessreviews/definitions/{id}/instances/{id}/stages/{id}/decisions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgIdentityGovernanceAccessReviewDefinitionInstanceStageDecision, Update-MgBetaIdentityGovernanceAccessReviewDefinitionInstanceStageDecision |
| GET | `/identitygovernance/accessreviews/definitions/{id}/instances/{id}/stages/{id}/decisions/filterbycurrentuser(on={id})` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) | Invoke-MgFilterIdentityGovernanceAccessReviewDefinitionInstanceStageDecisionByCurrentUser, Invoke-MgBetaFilterIdentityGovernanceAccessReviewDefinitionInstanceStageDecisionByCurrentUser |
| POST | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/stages/{id}/stop` | v1.0, beta | Application, Delegated | Application, Delegated |  | Stop-MgIdentityGovernanceAccessReviewDefinitionInstanceStage, Stop-MgBetaIdentityGovernanceAccessReviewDefinitionInstanceStage |
| GET | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/stages/filterByCurrentUser(on='reviewer')` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) | Invoke-MgFilterIdentityGovernanceAccessReviewDefinitionInstanceStageByCurrentUser, Invoke-MgBetaFilterIdentityGovernanceAccessReviewDefinitionInstanceStageByCurrentUser |
| POST | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/stop` | v1.0, beta | Application, Delegated | Application, Delegated |  | Stop-MgIdentityGovernanceAccessReviewDefinitionInstance, Stop-MgBetaIdentityGovernanceAccessReviewDefinitionInstance |
| POST | `/identityGovernance/accessReviews/definitions/{id}/instances/{id}/stopApplyDecisions` | beta | Application, Delegated | Application, Delegated |  | Stop-MgBetaIdentityGovernanceAccessReviewDefinitionInstanceApplyDecision |
| GET | `/identityGovernance/accessReviews/definitions/{id}/instances/filterByCurrentUser(on='reviewer')` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) | Invoke-MgFilterIdentityGovernanceAccessReviewDefinitionInstanceByCurrentUser, Invoke-MgBetaFilterIdentityGovernanceAccessReviewDefinitionInstanceByCurrentUser |
| GET | `/identityGovernance/accessReviews/definitions/filterByCurrentUser(on='reviewer')` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) | Invoke-MgFilterIdentityGovernanceAccessReviewDefinitionByCurrentUser, Invoke-MgBetaFilterIdentityGovernanceAccessReviewDefinitionByCurrentUser |
| GET | `/identityGovernance/accessReviews/historyDefinitions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewHistoryDefinition, Get-MgBetaIdentityGovernanceAccessReviewHistoryDefinition |
| POST | `/identityGovernance/accessReviews/historyDefinitions` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityGovernanceAccessReviewHistoryDefinition, New-MgBetaIdentityGovernanceAccessReviewHistoryDefinition |
| GET | `/identityGovernance/accessReviews/historyDefinitions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewHistoryDefinition, Get-MgBetaIdentityGovernanceAccessReviewHistoryDefinition |
| GET | `/identityGovernance/accessReviews/historyDefinitions/{id}/instances` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewHistoryDefinitionInstance, Get-MgBetaIdentityGovernanceAccessReviewHistoryDefinitionInstance |
| POST | `/identityGovernance/accessReviews/historyDefinitions/{id}/instances/{id}/generateDownloadUri` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityGovernanceAccessReviewHistoryDefinitionInstanceDownloadUri, New-MgBetaIdentityGovernanceAccessReviewHistoryDefinitionInstanceDownloadUri |
| GET | `/identityGovernance/accessReviews/unified/definitions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewUnifiedDefinition, Get-MgBetaIdentityGovernanceAccessReviewUnifiedDefinition |
| POST | `/identityGovernance/accessReviews/unified/definitions` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityGovernanceAccessReviewUnifiedDefinition, New-MgBetaIdentityGovernanceAccessReviewUnifiedDefinition |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewUnifiedDefinition, Get-MgBetaIdentityGovernanceAccessReviewUnifiedDefinition |
| PUT | `/identitygovernance/accessreviews/unified/definitions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identitygovernance/accessreviews/unified/definitions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgIdentityGovernanceAccessReviewUnifiedDefinition, Remove-MgBetaIdentityGovernanceAccessReviewUnifiedDefinition |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) | Get-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstance, Get-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstance |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstance, Get-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstance |
| PUT | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/applydecisions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Add-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstanceDecision, Add-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstanceDecision |
| POST | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/batchrecorddecisions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/contactedreviewers` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) | Get-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstanceContactedReviewer, Get-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstanceContactedReviewer |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/decisions` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) | Get-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstanceDecision, Get-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstanceDecision |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/decisions/{id}` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) | Get-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstanceDecision, Get-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstanceDecision |
| PATCH | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/decisions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstanceDecision, Update-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstanceDecision |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/decisions/filterbycurrentuser(on={id})` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) | Invoke-MgFilterIdentityGovernanceAccessReviewUnifiedDefinitionInstanceDecisionByCurrentUser, Invoke-MgBetaFilterIdentityGovernanceAccessReviewUnifiedDefinitionInstanceDecisionByCurrentUser |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/reports` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) |  |
| POST | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/reports` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/reports/{id}` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) |  |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/reports/{id}/content` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) |  |
| POST | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/reports/{id}/generatedownloaduri` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/resetdecisions` | v1.0, beta | Application, Delegated | Application, Delegated |  | Reset-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstanceDecision, Reset-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstanceDecision |
| POST | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/sendreminder` | v1.0, beta | Application, Delegated | Application, Delegated |  | Send-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstanceReminder, Send-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstanceReminder |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/stages` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) | Get-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStage, Get-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStage |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/stages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStage, Get-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStage |
| PATCH | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/stages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStage, Update-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStage |
| POST | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/stages/{id}/acceptrecommendations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgAcceptIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStageRecommendation, Invoke-MgBetaAcceptIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStageRecommendation |
| POST | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/stages/{id}/batchrecorddecisions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/stages/{id}/decisions` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) | Get-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStageDecision, Get-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStageDecision |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/stages/{id}/decisions/{id}` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) | Get-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStageDecision, Get-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStageDecision |
| PATCH | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/stages/{id}/decisions/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStageDecision, Update-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStageDecision |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/stages/{id}/decisions/filterbycurrentuser(on={id})` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) | Invoke-MgFilterIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStageDecisionByCurrentUser, Invoke-MgBetaFilterIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStageDecisionByCurrentUser |
| POST | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/stages/{id}/stop` | v1.0, beta | Application, Delegated | Application, Delegated |  | Stop-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStage, Stop-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStage |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/stages/filterbycurrentuser(on={id})` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) | Invoke-MgFilterIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStageByCurrentUser, Invoke-MgBetaFilterIdentityGovernanceAccessReviewUnifiedDefinitionInstanceStageByCurrentUser |
| POST | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/{id}/stop` | v1.0, beta | Application, Delegated | Application, Delegated |  | Stop-MgIdentityGovernanceAccessReviewUnifiedDefinitionInstance, Stop-MgBetaIdentityGovernanceAccessReviewUnifiedDefinitionInstance |
| GET | `/identitygovernance/accessreviews/unified/definitions/{id}/instances/filterbycurrentuser(on={id})` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) | Invoke-MgFilterIdentityGovernanceAccessReviewUnifiedDefinitionInstanceByCurrentUser, Invoke-MgBetaFilterIdentityGovernanceAccessReviewUnifiedDefinitionInstanceByCurrentUser |
| GET | `/identitygovernance/accessreviews/unified/definitions/filterbycurrentuser(on={id})` | v1.0, beta | Application, Delegated |  | AccessReview.Read.All (Application) | Invoke-MgFilterIdentityGovernanceAccessReviewUnifiedDefinitionByCurrentUser, Invoke-MgBetaFilterIdentityGovernanceAccessReviewUnifiedDefinitionByCurrentUser |
| POST | `/identityGovernance/accessReviews/unified/instances/{id}/batchApplyCustomDataProvidedResourceDecisions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/pendingAccessReviewInstances` | beta | Delegated |  | AccessReview.Read.All (Delegated) |  |
| POST | `/me/pendingAccessReviewInstances/{id}/acceptRecommendations` | beta | Delegated | Delegated |  |  |
| POST | `/me/pendingAccessReviewInstances/{id}/batchRecordDecisions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/me/pendingAccessReviewInstances/{id}/decisions` | beta | Delegated |  | AccessReview.Read.All (Delegated) |  |
| GET | `/users/{id}/pendingaccessreviewinstances` | beta | Delegated |  | AccessReview.Read.All (Delegated) |  |
| POST | `/users/{id}/pendingaccessreviewinstances/{id}/acceptrecommendations` | beta | Delegated | Delegated |  |  |
| POST | `/users/{id}/pendingaccessreviewinstances/{id}/batchrecorddecisions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/pendingaccessreviewinstances/{id}/decisions` | beta | Delegated |  | AccessReview.Read.All (Delegated) |  |

## Data it exposes

- [accessPackageCatalog](https://learn.microsoft.com/graph/api/resources/accesspackagecatalog?view=graph-rest-1.0)
- [accessreview](https://learn.microsoft.com/graph/api/resources/accessreview?view=graph-rest-1.0)
- [accessreviewdecision](https://learn.microsoft.com/graph/api/resources/accessreviewdecision?view=graph-rest-1.0)
- [accessReviewHistoryDefinition](https://learn.microsoft.com/graph/api/resources/accessreviewhistorydefinition?view=graph-rest-1.0)
- [accessReviewHistoryInstance](https://learn.microsoft.com/graph/api/resources/accessreviewhistoryinstance?view=graph-rest-1.0)
- [accessReviewHistoryScheduleSettings](https://learn.microsoft.com/graph/api/resources/accessreviewhistoryschedulesettings?view=graph-rest-1.0)
- [accessReviewInstance](https://learn.microsoft.com/graph/api/resources/accessreviewinstance?view=graph-rest-1.0)
- [accessReviewInstanceDecisionItem](https://learn.microsoft.com/graph/api/resources/accessreviewinstancedecisionitem?view=graph-rest-1.0)
- [accessReviewNotificationRecipientItem](https://learn.microsoft.com/graph/api/resources/accessreviewnotificationrecipientitem?view=graph-rest-1.0)
- [accessReviewQueryScope](https://learn.microsoft.com/graph/api/resources/accessreviewqueryscope?view=graph-rest-1.0)
- [accessreviewrecurrencesettings](https://learn.microsoft.com/graph/api/resources/accessreviewrecurrencesettings?view=graph-rest-1.0)
- [accessReviewReviewer](https://learn.microsoft.com/graph/api/resources/accessreviewreviewer?view=graph-rest-1.0)
- [accessReviewReviewerScope](https://learn.microsoft.com/graph/api/resources/accessreviewreviewerscope?view=graph-rest-1.0)
- [accessreviews-root](https://learn.microsoft.com/graph/api/resources/accessreviews-root?view=graph-rest-1.0)
- [accessReviewScheduleDefinition](https://learn.microsoft.com/graph/api/resources/accessreviewscheduledefinition?view=graph-rest-1.0)
- [accessReviewScheduleSettings](https://learn.microsoft.com/graph/api/resources/accessreviewschedulesettings?view=graph-rest-1.0)
- [accessReviewScope](https://learn.microsoft.com/graph/api/resources/accessreviewscope?view=graph-rest-1.0)
- [accessReviewStage](https://learn.microsoft.com/graph/api/resources/accessreviewstage?view=graph-rest-1.0)
- [accessReviewStageSettings](https://learn.microsoft.com/graph/api/resources/accessreviewstagesettings?view=graph-rest-1.0)
- [accessreviewsv2-overview](https://learn.microsoft.com/graph/api/resources/accessreviewsv2-overview?view=graph-rest-1.0)
- [businessflowtemplate](https://learn.microsoft.com/graph/api/resources/businessflowtemplate?view=graph-rest-1.0)
- [enums](https://learn.microsoft.com/graph/api/resources/enums?view=graph-rest-1.0)
- [identity](https://learn.microsoft.com/graph/api/resources/identity?view=graph-rest-1.0)
- [principalResourceMembershipsScope](https://learn.microsoft.com/graph/api/resources/principalresourcemembershipsscope?view=graph-rest-1.0)
- [programcontrol](https://learn.microsoft.com/graph/api/resources/programcontrol?view=graph-rest-1.0)
- [unifiedRoot](https://learn.microsoft.com/graph/api/resources/unifiedroot?view=graph-rest-1.0)
- [userIdentity](https://learn.microsoft.com/graph/api/resources/useridentity?view=graph-rest-1.0)
