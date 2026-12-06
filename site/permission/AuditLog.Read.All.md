# AuditLog.Read.All

> Allows the app to read and query your audit log activities, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AuditLog.Read.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read all audit log data
- Description: Allows the app to read and query your audit log activities, without a signed-in user.
- ID: b0afded3-3588-46d8-8b3d-9842eff778da
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read audit log data
- Description: Allows the app to read and query your audit log activities, on behalf of the signed-in user.
- ID: e4c9e354-4dc5-45b8-9e7c-e1393b0b1a20
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (47)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/auditLogs/auditActivityTypes` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAuditLogAuditActivityType |
| GET | `/auditLogs/directoryaudits` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAuditLogDirectoryAudit, Get-MgBetaAuditLogDirectoryAudit |
| GET | `/auditLogs/directoryAudits/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAuditLogDirectoryAudit, Get-MgBetaAuditLogDirectoryAudit |
| GET | `/auditLogs/directoryAudits/microsoft.graph.appManagementAudit` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/auditLogs/directoryAudits/microsoft.graph.appManagementAudit/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/auditLogs/getSummarizedMSISignIns(aggregationWindow='{id}')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAuditLogSummarizedMsiSignIn |
| GET | `/auditLogs/getSummarizedNonInteractiveSignIns(aggregationWindow='{id}')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAuditLogSummarizedNonInteractiveSignIn |
| GET | `/auditLogs/getSummarizedServicePrincipalSignIns(aggregationWindow='{id}')` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAuditLogSummarizedServicePrincipalSignIn |
| GET | `/auditLogs/provisioning` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAuditLogProvisioning, Get-MgBetaAuditLogProvisioning |
| GET | `/auditLogs/resourcePolicy` | beta | Application, Delegated |  | ResourcePolicyEvaluationEvent.Read.All (Application) |  |
| GET | `/auditLogs/resourcePolicy/{id}` | beta | Application, Delegated |  | ResourcePolicyEvaluationEvent.Read.All (Application) |  |
| GET | `/auditLogs/signInEventsAppSummary` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAuditLogSignInEventAppSummary |
| GET | `/auditLogs/signInEventsSummary` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAuditLogSignInEventSummary |
| GET | `/auditLogs/signIns` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAuditLogSignIn, Get-MgBetaAuditLogSignIn |
| GET | `/auditLogs/signIns/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAuditLogSignIn, Get-MgBetaAuditLogSignIn |
| GET | `/auditLogs/signUps` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAuditLogSignUp |
| GET | `/auditLogs/signUps/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAuditLogSignUp |
| GET | `/reports/appCredentialSignInActivities` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportAppCredentialSignInActivity |
| GET | `/reports/appCredentialSignInActivities/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportAppCredentialSignInActivity |
| GET | `/reports/authenticationMethods/userEventsSummary` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportAuthenticationMethodUserEventSummary |
| GET | `/reports/authenticationMethods/userMfaSignInSummary` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportAuthenticationMethodUserMfaSignInSummary |
| GET | `/reports/authenticationMethods/userPasswordResetsAndChangesSummary` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportAuthenticationMethodUserPasswordResetAndChangeSummary |
| GET | `/reports/authenticationMethods/userRegistrationActivity(period='{id}')` | beta | Delegated | Delegated |  | Invoke-MgBetaUserReportAuthenticationMethodRegistrationActivity |
| GET | `/reports/authenticationMethods/userRegistrationDetails` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportAuthenticationMethodUserRegistrationDetail, Get-MgBetaReportAuthenticationMethodUserRegistrationDetail |
| GET | `/reports/authenticationMethods/userRegistrationDetails/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportAuthenticationMethodUserRegistrationDetail, Get-MgBetaReportAuthenticationMethodUserRegistrationDetail |
| GET | `/reports/authenticationMethods/userSignInsByAuthMethodSummary(period='{id}')` | beta | Delegated | Delegated |  | Invoke-MgBetaSignReportAuthenticationMethod |
| GET | `/reports/authenticationMethods/usersRegisteredByFeature` | v1.0, beta | Delegated | Delegated |  | Invoke-MgGraphReportAuthenticationMethod, Invoke-MgBetaGraphReportAuthenticationMethod |
| GET | `/reports/authenticationMethods/usersRegisteredByMethod` | v1.0, beta | Delegated | Delegated |  |  |
| GET | `/reports/conditionalaccess/getconditionalaccessimpactanalyzerdata` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/conditionalaccess/getconditionalaccessperpolicyhighvalueidentityimpact` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/conditionalaccess/getconditionalaccessperpolicyimpactsummary` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/conditionalaccess/protectedapps` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/conditionalaccess/securityalerts` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/conditionalaccess/unprotectedapps` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/correlations` | beta | Application, Delegated |  | ProvisioningLog.Read.All (Application) | Get-MgBetaReportCorrelation |
| GET | `/reports/correlations/{id}` | beta | Application, Delegated |  | ProvisioningLog.Read.All (Application) | Get-MgBetaReportCorrelation |
| GET | `/reports/correlations/{id}/identities` | beta | Application, Delegated |  | ProvisioningLog.Read.All (Application) | Get-MgBetaReportCorrelationIdentity |
| GET | `/reports/correlations/{id}/identities/{id}` | beta | Application, Delegated |  | ProvisioningLog.Read.All (Application) | Get-MgBetaReportCorrelationIdentity |
| GET | `/reports/getAppManagementAuditSummary` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/reconciliations/provisioning` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/reconciliations/provisioning/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/reconciliations/provisioning/{id}/identities` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/reconciliations/provisioning/{id}/identities/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/reports/servicePrincipalSignInActivities` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportServicePrincipalSignInActivity |
| GET | `/reports/servicePrincipalSignInActivities/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaReportServicePrincipalSignInActivity |
| GET | `/users/{id}/agentSignInSessions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/users/{id}/agentSignInSessions/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [appCredentialSignInActivity](https://learn.microsoft.com/graph/api/resources/appcredentialsigninactivity?view=graph-rest-1.0)
- [appManagementAudit](https://learn.microsoft.com/graph/api/resources/appmanagementaudit?view=graph-rest-1.0)
- [auditActivityType](https://learn.microsoft.com/graph/api/resources/auditactivitytype?view=graph-rest-1.0)
- [correlatedIdentity](https://learn.microsoft.com/graph/api/resources/correlatedidentity?view=graph-rest-1.0)
- [directoryAudit](https://learn.microsoft.com/graph/api/resources/directoryaudit?view=graph-rest-1.0)
- [identityCorrelation](https://learn.microsoft.com/graph/api/resources/identitycorrelation?view=graph-rest-1.0)
- [provisioningObjectSummary](https://learn.microsoft.com/graph/api/resources/provisioningobjectsummary?view=graph-rest-1.0)
- [resourcePolicyEvaluationEvent](https://learn.microsoft.com/graph/api/resources/resourcepolicyevaluationevent?view=graph-rest-1.0)
- [selfServiceSignUp](https://learn.microsoft.com/graph/api/resources/selfservicesignup?view=graph-rest-1.0)
- [servicePrincipalSignInActivity](https://learn.microsoft.com/graph/api/resources/serviceprincipalsigninactivity?view=graph-rest-1.0)
- [signIn](https://learn.microsoft.com/graph/api/resources/signin?view=graph-rest-1.0)
- [signInEventsActivity](https://learn.microsoft.com/graph/api/resources/signineventsactivity?view=graph-rest-1.0)
- [signInEventsAppActivity](https://learn.microsoft.com/graph/api/resources/signineventsappactivity?view=graph-rest-1.0)
- [summarizedSignIn](https://learn.microsoft.com/graph/api/resources/summarizedsignin?view=graph-rest-1.0)
- [userEventsSummary](https://learn.microsoft.com/graph/api/resources/usereventssummary?view=graph-rest-1.0)
- [userMfaSignInSummary](https://learn.microsoft.com/graph/api/resources/usermfasigninsummary?view=graph-rest-1.0)
- [userPasswordResetsAndChangesSummary](https://learn.microsoft.com/graph/api/resources/userpasswordresetsandchangessummary?view=graph-rest-1.0)
- [userRegistrationActivitySummary](https://learn.microsoft.com/graph/api/resources/userregistrationactivitysummary?view=graph-rest-1.0)
- [userRegistrationDetails](https://learn.microsoft.com/graph/api/resources/userregistrationdetails?view=graph-rest-1.0)
- [userRegistrationFeatureSummary](https://learn.microsoft.com/graph/api/resources/userregistrationfeaturesummary?view=graph-rest-1.0)
- [userRegistrationMethodSummary](https://learn.microsoft.com/graph/api/resources/userregistrationmethodsummary?view=graph-rest-1.0)
- [userSignInUsageByAuthMethodActivity](https://learn.microsoft.com/graph/api/resources/usersigninusagebyauthmethodactivity?view=graph-rest-1.0)
