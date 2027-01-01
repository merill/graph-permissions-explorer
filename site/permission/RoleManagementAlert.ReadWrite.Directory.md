# RoleManagementAlert.ReadWrite.Directory

> Allows the app to read and manage the role-based access control (RBAC) alerts for your company's directory, on behalf of the signed-in user. This includes managing alert settings, initiating alert scans, dismissing alerts, remediating alert incidents, and reading alert statuses, alert definitions, alert configurations and incidents that lead to an alert.

Source: https://graphpermissions.merill.net/permission/RoleManagementAlert.ReadWrite.Directory.html
Data checked: 2027-01-01

## Permission types

### Application

- Display name: Read all alert data, configure alerts, and take actions on all alerts for your company's directory
- Description: Allows the app to read and manage all role-based access control (RBAC) alerts for your company's directory, without a signed-in user. This includes managing alert settings, initiating alert scans, dismissing alerts, remediating alert incidents, and reading alert statuses, alert definitions, alert configurations and incidents that lead to an alert.
- ID: 11059518-d6a6-4851-98ed-509268489c4a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all alert data, configure alerts, and take actions on all alerts for your company's directory
- Description: Allows the app to read and manage the role-based access control (RBAC) alerts for your company's directory, on behalf of the signed-in user. This includes managing alert settings, initiating alert scans, dismissing alerts, remediating alert incidents, and reading alert statuses, alert definitions, alert configurations and incidents that lead to an alert.
- ID: 435644c6-a5b1-40bf-8f52-fe8e5b53e19c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (13)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/roleManagementAlerts/alertConfigurations?$filter=scopeIdeq'scopeId'andscopeTypeeq'scopeType'` | beta | Application, Delegated |  | RoleManagementAlert.Read.Directory (Application) | Get-MgBetaIdentityGovernanceRoleManagementAlertConfiguration |
| GET | `/identityGovernance/roleManagementAlerts/alertConfigurations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityGovernanceRoleManagementAlertConfiguration |
| PATCH | `/identityGovernance/roleManagementAlerts/alertConfigurations/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaIdentityGovernanceRoleManagementAlertConfiguration |
| GET | `/identityGovernance/roleManagementAlerts/alertDefinitions?$filter=scopeIdeq'scopeId'andscopeTypeeq'scopeType'` | beta | Application, Delegated |  | RoleManagementAlert.Read.Directory (Application) | Get-MgBetaIdentityGovernanceRoleManagementAlertDefinition |
| GET | `/identityGovernance/roleManagementAlerts/alertDefinitions/{id}` | beta | Application, Delegated |  | RoleManagementAlert.Read.Directory (Application) | Get-MgBetaIdentityGovernanceRoleManagementAlertDefinition |
| GET | `/identityGovernance/roleManagementAlerts/alerts?$filter=scopeIdeq'scopeId'andscopeTypeeq'scopeType'` | beta | Application, Delegated |  | RoleManagementAlert.Read.Directory (Application) | Get-MgBetaIdentityGovernanceRoleManagementAlert |
| GET | `/identityGovernance/roleManagementAlerts/alerts/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityGovernanceRoleManagementAlert |
| PATCH | `/identityGovernance/roleManagementAlerts/alerts/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/roleManagementAlerts/alerts/{id}/alertIncidents` | beta | Application, Delegated |  | RoleManagementAlert.Read.Directory (Application) | Get-MgBetaIdentityGovernanceRoleManagementAlertIncident |
| GET | `/identityGovernance/roleManagementAlerts/alerts/{id}/alertIncidents/{id}` | beta | Application, Delegated |  | RoleManagementAlert.Read.Directory (Application) | Get-MgBetaIdentityGovernanceRoleManagementAlertIncident |
| POST | `/identityGovernance/roleManagementAlerts/alerts/{id}/alertIncidents/{id}/remediate` | beta | Application, Delegated | Application, Delegated |  | Invoke-MgBetaRemediateIdentityGovernanceRoleManagementAlertIncident |
| POST | `/identityGovernance/roleManagementAlerts/alerts/refresh` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityGovernance/roleManagementAlerts/operations/{id}` | beta | Application, Delegated |  | RoleManagementAlert.Read.Directory (Application), UserAuthenticationMethod.Read.All (Delegated) | Get-MgBetaIdentityGovernanceRoleManagementAlertOperation |

## Data it exposes

- [invalidLicenseAlertConfiguration](https://learn.microsoft.com/graph/api/resources/invalidlicensealertconfiguration?view=graph-rest-1.0)
- [invalidLicenseAlertIncident](https://learn.microsoft.com/graph/api/resources/invalidlicensealertincident?view=graph-rest-1.0)
- [longRunningOperation](https://learn.microsoft.com/graph/api/resources/longrunningoperation?view=graph-rest-1.0)
- [noMfaOnRoleActivationAlertConfiguration](https://learn.microsoft.com/graph/api/resources/nomfaonroleactivationalertconfiguration?view=graph-rest-1.0)
- [noMfaOnRoleActivationAlertIncident](https://learn.microsoft.com/graph/api/resources/nomfaonroleactivationalertincident?view=graph-rest-1.0)
- [redundantAssignmentAlertConfiguration](https://learn.microsoft.com/graph/api/resources/redundantassignmentalertconfiguration?view=graph-rest-1.0)
- [redundantAssignmentAlertIncident](https://learn.microsoft.com/graph/api/resources/redundantassignmentalertincident?view=graph-rest-1.0)
- [rolesAssignedOutsidePrivilegedIdentityManagementAlertConfiguration](https://learn.microsoft.com/graph/api/resources/rolesassignedoutsideprivilegedidentitymanagementalertconfiguration?view=graph-rest-1.0)
- [sequentialActivationRenewalsAlertConfiguration](https://learn.microsoft.com/graph/api/resources/sequentialactivationrenewalsalertconfiguration?view=graph-rest-1.0)
- [sequentialActivationRenewalsAlertIncident](https://learn.microsoft.com/graph/api/resources/sequentialactivationrenewalsalertincident?view=graph-rest-1.0)
- [staleSignInAlertConfiguration](https://learn.microsoft.com/graph/api/resources/stalesigninalertconfiguration?view=graph-rest-1.0)
- [staleSignInAlertIncident](https://learn.microsoft.com/graph/api/resources/stalesigninalertincident?view=graph-rest-1.0)
- [tooManyGlobalAdminsAssignedToTenantAlertConfiguration](https://learn.microsoft.com/graph/api/resources/toomanyglobaladminsassignedtotenantalertconfiguration?view=graph-rest-1.0)
- [tooManyGlobalAdminsAssignedToTenantAlertIncident](https://learn.microsoft.com/graph/api/resources/toomanyglobaladminsassignedtotenantalertincident?view=graph-rest-1.0)
- [unifiedRoleManagementAlert](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementalert?view=graph-rest-1.0)
- [unifiedRoleManagementAlertConfiguration](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementalertconfiguration?view=graph-rest-1.0)
- [unifiedRoleManagementAlertDefinition](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementalertdefinition?view=graph-rest-1.0)
- [unifiedRoleManagementAlertIncident](https://learn.microsoft.com/graph/api/resources/unifiedrolemanagementalertincident?view=graph-rest-1.0)
