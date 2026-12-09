# IdentityProvider.Read.All

> Allows the app to read your organization’s identity (authentication) providers’ properties on behalf of the user.

Source: https://graphpermissions.merill.net/permission/IdentityProvider.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read identity providers
- Description: Allows the app to read your organization’s identity (authentication) providers’ properties without a signed in user.
- ID: e321f0bb-e7f7-481e-bb28-e3b0b32d4bd0
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read identity providers
- Description: Allows the app to read your organization’s identity (authentication) providers’ properties on behalf of the user.
- ID: 43781733-b5a7-4d1b-98f4-e8edff23e1a9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/federationconfigurations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryFederationConfiguration, Get-MgBetaDirectoryFederationConfiguration |
| GET | `/directory/federationconfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryFederationConfiguration, Get-MgBetaDirectoryFederationConfiguration |
| GET | `/directory/federationConfigurations/microsoft.graph.samlOrWsFedExternalDomainFederation/{id}/domains` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identity/identityProviders` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityProvider, Get-MgBetaIdentityProvider |
| GET | `/identity/identityProviders/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityProvider, Get-MgBetaIdentityProvider |
| GET | `/identity/identityProviders/availableProviderTypes` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgAvailableIdentityProviderType, Invoke-MgBetaAvailableIdentityProviderType |
| GET | `/identityProviders` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityProviders/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityProviders/availableProviderTypes` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [appleManagedIdentityProvider](https://learn.microsoft.com/graph/api/resources/applemanagedidentityprovider?view=graph-rest-1.0)
- [builtInIdentityProvider](https://learn.microsoft.com/graph/api/resources/builtinidentityprovider?view=graph-rest-1.0)
- [externalDomainName](https://learn.microsoft.com/graph/api/resources/externaldomainname?view=graph-rest-1.0)
- [identityprovider](https://learn.microsoft.com/graph/api/resources/identityprovider?view=graph-rest-1.0)
- [identityProviderBase](https://learn.microsoft.com/graph/api/resources/identityproviderbase?view=graph-rest-1.0)
- [oidcIdentityProvider](https://learn.microsoft.com/graph/api/resources/oidcidentityprovider?view=graph-rest-1.0)
- [openIdConnectIdentityProvider](https://learn.microsoft.com/graph/api/resources/openidconnectidentityprovider?view=graph-rest-1.0)
- [openidconnectprovider](https://learn.microsoft.com/graph/api/resources/openidconnectprovider?view=graph-rest-1.0)
- [samlOrWsFedExternalDomainFederation](https://learn.microsoft.com/graph/api/resources/samlorwsfedexternaldomainfederation?view=graph-rest-1.0)
- [socialIdentityProvider](https://learn.microsoft.com/graph/api/resources/socialidentityprovider?view=graph-rest-1.0)
