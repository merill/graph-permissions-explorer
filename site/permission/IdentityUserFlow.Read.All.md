# IdentityUserFlow.Read.All

> Allows the app to read your organization's user flows, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IdentityUserFlow.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all identity user flows
- Description: Allows the app to read your organization's user flows, without a signed-in user.
- ID: 1b0c317f-dd31-4305-9932-259a8b6e8099
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all identity user flows
- Description: Allows the app to read your organization's user flows, on behalf of the signed-in user.
- ID: 2903d63d-4611-4d43-99ce-a33f3f52e343
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (32)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identity/b2cUserFlows` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityB2CUserFlow |
| GET | `/identity/b2cUserFlows/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityB2CUserFlow |
| GET | `/identity/b2cUserFlows/{id}/languages` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityB2CUserFlowLanguage |
| GET | `/identity/b2cuserflows/{id}/languages/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityB2CUserFlowLanguage |
| GET | `/identity/b2cUserFlows/{id}/languages/{id}/defaultPages` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityB2CUserFlowLanguageDefaultPage |
| GET | `/identity/b2cuserflows/{id}/languages/{id}/defaultpages/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityB2CUserFlowLanguageDefaultPage |
| GET | `/identity/b2cUserFlows/{id}/languages/{id}/defaultPages/{id}/$value` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityB2CUserFlowLanguageDefaultPageContent |
| GET | `/identity/b2cUserFlows/{id}/languages/{id}/overridesPages` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityB2CUserFlowLanguageOverridePage |
| GET | `/identity/b2cuserflows/{id}/languages/{id}/overridespages/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityB2CUserFlowLanguageOverridePage |
| GET | `/identity/b2cUserFlows/{id}/languages/{id}/overridesPages/{id}/$value` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityB2CUserFlowLanguageOverridePageContent |
| GET | `/identity/b2cUserFlows/{id}/userAttributeAssignments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityB2CUserFlowUserAttributeAssignment |
| GET | `/identity/b2cUserFlows/{id}/userAttributeAssignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityB2CUserFlowUserAttributeAssignment |
| GET | `/identity/b2cUserFlows/{id}/userAttributeAssignments/getOrder` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityB2CUserFlowUserAttributeAssignmentOrder |
| GET | `/identity/b2xUserFlows` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityB2XUserFlow, Get-MgBetaIdentityB2XUserFlow |
| GET | `/identity/b2xUserFlows/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityB2XUserFlow, Get-MgBetaIdentityB2XUserFlow |
| GET | `/identity/b2xUserFlows/{id}/languages` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityB2XUserFlowLanguage, Get-MgBetaIdentityB2XUserFlowLanguage |
| GET | `/identity/b2xuserflows/{id}/languages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityB2XUserFlowLanguage, Get-MgBetaIdentityB2XUserFlowLanguage |
| GET | `/identity/b2xUserFlows/{id}/languages/{id}/defaultPages` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityB2XUserFlowLanguageDefaultPage, Get-MgBetaIdentityB2XUserFlowLanguageDefaultPage |
| GET | `/identity/b2xuserflows/{id}/languages/{id}/defaultpages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityB2XUserFlowLanguageDefaultPage, Get-MgBetaIdentityB2XUserFlowLanguageDefaultPage |
| GET | `/identity/b2xUserFlows/{id}/languages/{id}/defaultPages/{id}/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityB2XUserFlowLanguageDefaultPageContent, Get-MgBetaIdentityB2XUserFlowLanguageDefaultPageContent |
| GET | `/identity/b2xUserFlows/{id}/languages/{id}/overridesPages` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityB2XUserFlowLanguageOverridePage, Get-MgBetaIdentityB2XUserFlowLanguageOverridePage |
| GET | `/identity/b2xuserflows/{id}/languages/{id}/overridespages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityB2XUserFlowLanguageOverridePage, Get-MgBetaIdentityB2XUserFlowLanguageOverridePage |
| GET | `/identity/b2xUserFlows/{id}/languages/{id}/overridesPages/{id}/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityB2XUserFlowLanguageOverridePageContent, Get-MgBetaIdentityB2XUserFlowLanguageOverridePageContent |
| GET | `/identity/b2xUserFlows/{id}/userAttributeAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityB2XUserFlowUserAttributeAssignment, Get-MgBetaIdentityB2XUserFlowUserAttributeAssignment |
| GET | `/identity/b2xUserFlows/{id}/userAttributeAssignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityB2XUserFlowUserAttributeAssignment, Get-MgBetaIdentityB2XUserFlowUserAttributeAssignment |
| GET | `/identity/b2xUserFlows/{id}/userAttributeAssignments/getOrder` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityB2XUserFlowUserAttributeAssignmentOrder, Get-MgBetaIdentityB2XUserFlowUserAttributeAssignmentOrder |
| GET | `/identity/userFlowAttributes` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityUserFlowAttribute, Get-MgBetaIdentityUserFlowAttribute |
| GET | `/identity/userFlowAttributes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityUserFlowAttribute, Get-MgBetaIdentityUserFlowAttribute |
| GET | `/identity/userFlows` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityUserFlow |
| GET | `/identity/userFlows/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityUserFlow |
| GET | `identity/b2cUserFlows/{id}/languages/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `identity/b2xUserFlows/{id}/languages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [assignmentOrder](https://learn.microsoft.com/graph/api/resources/assignmentorder?view=graph-rest-1.0)
- [b2cIdentityUserFlow](https://learn.microsoft.com/graph/api/resources/b2cidentityuserflow?view=graph-rest-1.0)
- [b2xIdentityUserFlow](https://learn.microsoft.com/graph/api/resources/b2xidentityuserflow?view=graph-rest-1.0)
- [identityUserFlow](https://learn.microsoft.com/graph/api/resources/identityuserflow?view=graph-rest-1.0)
- [identityUserFlowAttribute](https://learn.microsoft.com/graph/api/resources/identityuserflowattribute?view=graph-rest-1.0)
- [identityUserFlowAttributeAssignment](https://learn.microsoft.com/graph/api/resources/identityuserflowattributeassignment?view=graph-rest-1.0)
- [userFlowLanguageConfiguration](https://learn.microsoft.com/graph/api/resources/userflowlanguageconfiguration?view=graph-rest-1.0)
- [userFlowLanguagePage](https://learn.microsoft.com/graph/api/resources/userflowlanguagepage?view=graph-rest-1.0)
