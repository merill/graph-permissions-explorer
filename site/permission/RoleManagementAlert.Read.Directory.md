# RoleManagementAlert.Read.Directory

> Allows the app to read the role-based access control (RBAC) alerts for your company's directory, on behalf of the signed-in user. This includes reading alert statuses, alert definitions, alert configurations and incidents that lead to an alert.

Source: https://graphpermissions.merill.net/permission/RoleManagementAlert.Read.Directory.html
Data checked: 2027-01-01

## Permission types

### Application

- Display name: Read all alert data for your company's directory
- Description: Allows the app to read all role-based access control (RBAC) alerts for your company's directory, without a signed-in user. This includes reading alert statuses, alert definitions, alert configurations and incidents that lead to an alert.
- ID: ef31918f-2d50-4755-8943-b8638c0a077e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all alert data for your company's directory
- Description: Allows the app to read the role-based access control (RBAC) alerts for your company's directory, on behalf of the signed-in user. This includes reading alert statuses, alert definitions, alert configurations and incidents that lead to an alert.
- ID: cce71173-f76d-446e-97ff-efb2d82e11b1
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identityGovernance/roleManagementAlerts/alertConfigurations?$filter=scopeIdeq'scopeId'andscopeTypeeq'scopeType'` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityGovernanceRoleManagementAlertConfiguration |
| GET | `/identityGovernance/roleManagementAlerts/alertConfigurations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityGovernanceRoleManagementAlertConfiguration |
| GET | `/identityGovernance/roleManagementAlerts/alertDefinitions?$filter=scopeIdeq'scopeId'andscopeTypeeq'scopeType'` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityGovernanceRoleManagementAlertDefinition |
| GET | `/identityGovernance/roleManagementAlerts/alertDefinitions/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityGovernanceRoleManagementAlertDefinition |
| GET | `/identityGovernance/roleManagementAlerts/alerts?$filter=scopeIdeq'scopeId'andscopeTypeeq'scopeType'` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityGovernanceRoleManagementAlert |
| GET | `/identityGovernance/roleManagementAlerts/alerts/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityGovernanceRoleManagementAlert |
| GET | `/identityGovernance/roleManagementAlerts/alerts/{id}/alertIncidents` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityGovernanceRoleManagementAlertIncident |
| GET | `/identityGovernance/roleManagementAlerts/alerts/{id}/alertIncidents/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityGovernanceRoleManagementAlertIncident |
| GET | `/identityGovernance/roleManagementAlerts/operations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityGovernanceRoleManagementAlertOperation |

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
