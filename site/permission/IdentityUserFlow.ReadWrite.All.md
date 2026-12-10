# IdentityUserFlow.ReadWrite.All

> Allows the app to read or write your organization's user flows, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IdentityUserFlow.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write all identity user flows
- Description: Allows the app to read or write your organization's user flows, without a signed-in user.
- ID: 65319a09-a2be-469d-8782-f6b07debf789
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all identity user flows
- Description: Allows the app to read or write your organization's user flows, on behalf of the signed-in user.
- ID: 281892cc-4dbf-4e3a-b6cc-b21029bb4e82
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (87)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identity/b2cUserFlows` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityB2CUserFlow |
| POST | `/identity/b2cUserFlows` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaIdentityB2CUserFlow |
| GET | `/identity/b2cUserFlows/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityB2CUserFlow |
| PATCH | `/identity/b2cUserFlows/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaIdentityB2CUserFlow |
| DELETE | `/identity/b2cUserFlows/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaIdentityB2CUserFlow |
| GET | `/identity/b2cuserflows/{id}/apiconnectorconfiguration` | beta | Application, Delegated | Application, Delegated |  |  |
| PUT | `/identity/b2cuserflows/{id}/apiconnectorconfiguration/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PUT | `/identity/b2cUserFlows/{id}/apiConnectorConfiguration/{id}/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identity/b2cuserflows/{id}/identityproviders` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/b2cUserFlows/{id}/identityProviders` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityB2CUserFlowIdentityProvider |
| DELETE | `/identity/b2cuserflows/{id}/identityproviders/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identity/b2cUserFlows/{id}/identityProviders/{id}/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identity/b2cUserFlows/{id}/identityProviders/$ref` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaIdentityB2CUserFlowIdentityProviderByRef |
| GET | `/identity/b2cUserFlows/{id}/languages` | beta | Application, Delegated |  | IdentityUserFlow.Read.All (Application) | Get-MgBetaIdentityB2CUserFlowLanguage |
| GET | `/identity/b2cuserflows/{id}/languages/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityB2CUserFlowLanguage |
| PUT | `/identity/b2cUserFlows/{id}/languages/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identity/b2cUserFlows/{id}/languages/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaIdentityB2CUserFlowLanguage |
| GET | `/identity/b2cUserFlows/{id}/languages/{id}/defaultPages` | beta | Application, Delegated |  | IdentityUserFlow.Read.All (Application) | Get-MgBetaIdentityB2CUserFlowLanguageDefaultPage |
| GET | `/identity/b2cuserflows/{id}/languages/{id}/defaultpages/{id}` | beta | Application, Delegated |  | IdentityUserFlow.Read.All (Application) | Get-MgBetaIdentityB2CUserFlowLanguageDefaultPage |
| GET | `/identity/b2cUserFlows/{id}/languages/{id}/defaultPages/{id}/$value` | beta | Application, Delegated |  | IdentityUserFlow.Read.All (Application) | Get-MgBetaIdentityB2CUserFlowLanguageDefaultPageContent |
| DELETE | `/identity/b2cuserflows/{id}/languages/{id}/overridespages` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/b2cUserFlows/{id}/languages/{id}/overridesPages` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityB2CUserFlowLanguageOverridePage |
| GET | `/identity/b2cuserflows/{id}/languages/{id}/overridespages/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityB2CUserFlowLanguageOverridePage |
| PUT | `/identity/b2cuserflows/{id}/languages/{id}/overridespages/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/b2cUserFlows/{id}/languages/{id}/overridesPages/{id}/$value` | beta | Application, Delegated |  | IdentityUserFlow.Read.All (Application) | Get-MgBetaIdentityB2CUserFlowLanguageOverridePageContent |
| PUT | `/identity/b2cUserFlows/{id}/languages/{id}/overridesPages/{id}/$value` | beta | Application, Delegated | Application, Delegated |  | Set-MgBetaIdentityB2CUserFlowLanguageOverridePageContent |
| DELETE | `/identity/b2cUserFlows/{id}/languages/{id}/overridesPages/$value` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/b2cUserFlows/{id}/userAttributeAssignments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityB2CUserFlowUserAttributeAssignment |
| POST | `/identity/b2cUserFlows/{id}/userAttributeAssignments` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaIdentityB2CUserFlowUserAttributeAssignment |
| GET | `/identity/b2cUserFlows/{id}/userAttributeAssignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityB2CUserFlowUserAttributeAssignment |
| PATCH | `/identity/b2cUserFlows/{id}/userAttributeAssignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaIdentityB2CUserFlowUserAttributeAssignment |
| DELETE | `/identity/b2cUserFlows/{id}/userAttributeAssignments/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaIdentityB2CUserFlowUserAttributeAssignment |
| GET | `/identity/b2cUserFlows/{id}/userAttributeAssignments/getOrder` | beta | Application, Delegated |  | IdentityUserFlow.Read.All (Application) | Get-MgBetaIdentityB2CUserFlowUserAttributeAssignmentOrder |
| POST | `/identity/b2cUserFlows/{id}/userAttributeAssignments/setOrder` | beta | Application, Delegated | Application, Delegated |  | Set-MgBetaIdentityB2CUserFlowUserAttributeAssignmentOrder |
| PATCH | `/identity/b2cuserflows/{id}/userflowidentityproviders` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/b2cUserFlows/{id}/userflowIdentityProviders` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identity/b2cuserflows/{id}/userflowidentityproviders/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identity/b2cUserFlows/{id}/userflowIdentityProviders/{id}/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identity/b2cUserFlows/{id}/userflowIdentityProviders/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/b2xUserFlows` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityB2XUserFlow, Get-MgBetaIdentityB2XUserFlow |
| POST | `/identity/b2xUserFlows` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityB2XUserFlow, New-MgBetaIdentityB2XUserFlow |
| GET | `/identity/b2xUserFlows/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityB2XUserFlow, Get-MgBetaIdentityB2XUserFlow |
| DELETE | `/identity/b2xUserFlows/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgIdentityB2XUserFlow, Remove-MgBetaIdentityB2XUserFlow |
| GET | `/identity/b2xuserflows/{id}/apiconnectorconfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityB2XUserFlowApiConnectorConfiguration, Get-MgBetaIdentityB2XUserFlowApiConnectorConfiguration |
| PUT | `/identity/b2xuserflows/{id}/apiconnectorconfiguration/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PUT | `/identity/b2xUserFlows/{id}/apiConnectorConfiguration/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identity/b2xuserflows/{id}/identityproviders` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/b2xUserFlows/{id}/identityProviders` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityB2XUserFlowIdentityProvider, Get-MgBetaIdentityB2XUserFlowIdentityProvider |
| DELETE | `/identity/b2xuserflows/{id}/identityproviders/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identity/b2xUserFlows/{id}/identityProviders/{id}/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identity/b2xUserFlows/{id}/identityProviders/$ref` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/b2xUserFlows/{id}/languages` | v1.0, beta | Application, Delegated |  | IdentityUserFlow.Read.All (Application) | Get-MgIdentityB2XUserFlowLanguage, Get-MgBetaIdentityB2XUserFlowLanguage |
| GET | `/identity/b2xuserflows/{id}/languages/{id}` | v1.0, beta | Application, Delegated |  | IdentityUserFlow.Read.All (Application) | Get-MgIdentityB2XUserFlowLanguage, Get-MgBetaIdentityB2XUserFlowLanguage |
| GET | `/identity/b2xUserFlows/{id}/languages/{id}/defaultPages` | v1.0, beta | Application, Delegated |  | IdentityUserFlow.Read.All (Application) | Get-MgIdentityB2XUserFlowLanguageDefaultPage, Get-MgBetaIdentityB2XUserFlowLanguageDefaultPage |
| GET | `/identity/b2xuserflows/{id}/languages/{id}/defaultpages/{id}` | v1.0, beta | Application, Delegated |  | IdentityUserFlow.Read.All (Application) | Get-MgIdentityB2XUserFlowLanguageDefaultPage, Get-MgBetaIdentityB2XUserFlowLanguageDefaultPage |
| GET | `/identity/b2xUserFlows/{id}/languages/{id}/defaultPages/{id}/$value` | v1.0, beta | Application, Delegated |  | IdentityUserFlow.Read.All (Application) | Get-MgIdentityB2XUserFlowLanguageDefaultPageContent, Get-MgBetaIdentityB2XUserFlowLanguageDefaultPageContent |
| DELETE | `/identity/b2xuserflows/{id}/languages/{id}/overridespages` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/b2xUserFlows/{id}/languages/{id}/overridesPages` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityB2XUserFlowLanguageOverridePage, Get-MgBetaIdentityB2XUserFlowLanguageOverridePage |
| GET | `/identity/b2xuserflows/{id}/languages/{id}/overridespages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityB2XUserFlowLanguageOverridePage, Get-MgBetaIdentityB2XUserFlowLanguageOverridePage |
| PUT | `/identity/b2xuserflows/{id}/languages/{id}/overridespages/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/b2xUserFlows/{id}/languages/{id}/overridesPages/{id}/$value` | v1.0, beta | Application, Delegated |  | IdentityUserFlow.Read.All (Application) | Get-MgIdentityB2XUserFlowLanguageOverridePageContent, Get-MgBetaIdentityB2XUserFlowLanguageOverridePageContent |
| PUT | `/identity/b2xUserFlows/{id}/languages/{id}/overridesPages/{id}/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgIdentityB2XUserFlowLanguageOverridePageContent, Set-MgBetaIdentityB2XUserFlowLanguageOverridePageContent |
| DELETE | `/identity/b2xUserFlows/{id}/languages/{id}/overridesPages/$value` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/b2xUserFlows/{id}/userAttributeAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityB2XUserFlowUserAttributeAssignment, Get-MgBetaIdentityB2XUserFlowUserAttributeAssignment |
| POST | `/identity/b2xUserFlows/{id}/userAttributeAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityB2XUserFlowUserAttributeAssignment, New-MgBetaIdentityB2XUserFlowUserAttributeAssignment |
| GET | `/identity/b2xUserFlows/{id}/userAttributeAssignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityB2XUserFlowUserAttributeAssignment, Get-MgBetaIdentityB2XUserFlowUserAttributeAssignment |
| PATCH | `/identity/b2xUserFlows/{id}/userAttributeAssignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgIdentityB2XUserFlowUserAttributeAssignment, Update-MgBetaIdentityB2XUserFlowUserAttributeAssignment |
| DELETE | `/identity/b2xUserFlows/{id}/userAttributeAssignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgIdentityB2XUserFlowUserAttributeAssignment, Remove-MgBetaIdentityB2XUserFlowUserAttributeAssignment |
| GET | `/identity/b2xUserFlows/{id}/userAttributeAssignments/getOrder` | v1.0, beta | Application, Delegated |  | IdentityUserFlow.Read.All (Application) | Get-MgIdentityB2XUserFlowUserAttributeAssignmentOrder, Get-MgBetaIdentityB2XUserFlowUserAttributeAssignmentOrder |
| POST | `/identity/b2xUserFlows/{id}/userAttributeAssignments/setOrder` | v1.0, beta | Application, Delegated | Application, Delegated |  | Set-MgIdentityB2XUserFlowUserAttributeAssignmentOrder, Set-MgBetaIdentityB2XUserFlowUserAttributeAssignmentOrder |
| PATCH | `/identity/b2xuserflows/{id}/userflowidentityproviders` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/b2xUserFlows/{id}/userflowIdentityProviders` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identity/b2xUserFlows/{id}/userflowIdentityProviders/{id}/$ref` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaIdentityB2XUserFlowIdentityProviderBaseByRef |
| PATCH | `/identity/b2xUserFlows/{id}/userflowIdentityProviders/$ref` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/userFlowAttributes` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityUserFlowAttribute, Get-MgBetaIdentityUserFlowAttribute |
| POST | `/identity/userFlowAttributes` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityUserFlowAttribute, New-MgBetaIdentityUserFlowAttribute |
| GET | `/identity/userFlowAttributes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityUserFlowAttribute, Get-MgBetaIdentityUserFlowAttribute |
| PATCH | `/identity/userFlowAttributes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgIdentityUserFlowAttribute, Update-MgBetaIdentityUserFlowAttribute |
| DELETE | `/identity/userFlowAttributes/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgIdentityUserFlowAttribute, Remove-MgBetaIdentityUserFlowAttribute |
| GET | `/identity/userFlows` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityUserFlow |
| POST | `/identity/userFlows` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaIdentityUserFlow |
| GET | `/identity/userFlows/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaIdentityUserFlow |
| DELETE | `/identity/userFlows/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaIdentityUserFlow |
| GET | `identity/b2cUserFlows/{id}/apiConnectorConfiguration` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `identity/b2cUserFlows/{id}/languages/{id}` | beta | Application, Delegated |  | IdentityUserFlow.Read.All (Application) |  |
| GET | `identity/b2xUserFlows/{id}/apiConnectorConfiguration` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `identity/b2xUserFlows/{id}/languages/{id}` | v1.0, beta | Application, Delegated |  | IdentityUserFlow.Read.All (Application) |  |

## Data it exposes

- [assignmentOrder](https://learn.microsoft.com/graph/api/resources/assignmentorder?view=graph-rest-1.0)
- [b2cIdentityUserFlow](https://learn.microsoft.com/graph/api/resources/b2cidentityuserflow?view=graph-rest-1.0)
- [b2xIdentityUserFlow](https://learn.microsoft.com/graph/api/resources/b2xidentityuserflow?view=graph-rest-1.0)
- [identityApiConnector](https://learn.microsoft.com/graph/api/resources/identityapiconnector?view=graph-rest-1.0)
- [identityprovider](https://learn.microsoft.com/graph/api/resources/identityprovider?view=graph-rest-1.0)
- [identityProviderBase](https://learn.microsoft.com/graph/api/resources/identityproviderbase?view=graph-rest-1.0)
- [identityUserFlow](https://learn.microsoft.com/graph/api/resources/identityuserflow?view=graph-rest-1.0)
- [identityUserFlowAttribute](https://learn.microsoft.com/graph/api/resources/identityuserflowattribute?view=graph-rest-1.0)
- [identityUserFlowAttributeAssignment](https://learn.microsoft.com/graph/api/resources/identityuserflowattributeassignment?view=graph-rest-1.0)
- [userAttributeValuesItem](https://learn.microsoft.com/graph/api/resources/userattributevaluesitem?view=graph-rest-1.0)
- [userFlowApiConnectorConfiguration](https://learn.microsoft.com/graph/api/resources/userflowapiconnectorconfiguration?view=graph-rest-1.0)
- [userFlowLanguageConfiguration](https://learn.microsoft.com/graph/api/resources/userflowlanguageconfiguration?view=graph-rest-1.0)
- [userFlowLanguagePage](https://learn.microsoft.com/graph/api/resources/userflowlanguagepage?view=graph-rest-1.0)
