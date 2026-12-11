# IdentityProvider.ReadWrite.All

> Allows the app to read and write your organization’s identity (authentication) providers’ properties on behalf of the user.

Source: https://graphpermissions.merill.net/permission/IdentityProvider.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write identity providers
- Description: Allows the app to read and write your organization’s identity (authentication) providers’ properties without a signed in user.
- ID: 90db2b9a-d928-4d33-a4dd-8442ae3d41e4
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write identity providers
- Description: Allows the app to read and write your organization’s identity (authentication) providers’ properties on behalf of the user.
- ID: f13ce604-1677-429f-90bd-8a10b9f01325
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (22)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/federationconfigurations` | v1.0, beta | Application, Delegated |  | IdentityProvider.Read.All (Application) | Get-MgDirectoryFederationConfiguration, Get-MgBetaDirectoryFederationConfiguration |
| POST | `/directory/federationconfigurations` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDirectoryFederationConfiguration, New-MgBetaDirectoryFederationConfiguration |
| GET | `/directory/federationconfigurations/{id}` | v1.0, beta | Application, Delegated |  | IdentityProvider.Read.All (Application) | Get-MgDirectoryFederationConfiguration, Get-MgBetaDirectoryFederationConfiguration |
| PATCH | `/directory/federationconfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDirectoryFederationConfiguration, Update-MgBetaDirectoryFederationConfiguration |
| DELETE | `/directory/federationconfigurations/{id}` | v1.0, beta | Application, Delegated |  | Domain.ReadWrite.All (Application) | Remove-MgDirectoryFederationConfiguration, Remove-MgBetaDirectoryFederationConfiguration |
| POST | `/directory/federationConfigurations/{id}/microsoft.graph.samlOrWsFedExternalDomainFederation/domains` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/directory/federationConfigurations/microsoft.graph.samlOrWsFedExternalDomainFederation` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/directory/federationConfigurations/microsoft.graph.samlOrWsFedExternalDomainFederation/{id}/domains` | v1.0, beta | Application, Delegated |  | IdentityProvider.Read.All (Application) |  |
| GET | `/identity/identityProviders` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityProvider, Get-MgBetaIdentityProvider |
| POST | `/identity/identityProviders` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgIdentityProvider, New-MgBetaIdentityProvider |
| GET | `/identity/identityProviders/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgIdentityProvider, Get-MgBetaIdentityProvider |
| PATCH | `/identity/identityProviders/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgIdentityProvider, Update-MgBetaIdentityProvider |
| DELETE | `/identity/identityProviders/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgIdentityProvider, Remove-MgBetaIdentityProvider |
| GET | `/identity/identityProviders/availableProviderTypes` | v1.0, beta | Application, Delegated |  | IdentityProvider.Read.All (Application) | Invoke-MgAvailableIdentityProviderType, Invoke-MgBetaAvailableIdentityProviderType |
| GET | `/identityProviders` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/identityProviders` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityProviders/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/identityProviders/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/identityProviders/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identityProviders/availableProviderTypes` | v1.0, beta | Application, Delegated |  | IdentityProvider.Read.All (Application) |  |
| DELETE | `directory/federationConfigurations/{id}` | v1.0, beta | Application, Delegated |  | Domain.ReadWrite.All (Application) |  |
| PATCH | `directory/federationConfigurations/graph.samlOrWsFedExternalDomainFederation/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [appleManagedIdentityProvider](https://learn.microsoft.com/graph/api/resources/applemanagedidentityprovider?view=graph-rest-1.0)
- [builtInIdentityProvider](https://learn.microsoft.com/graph/api/resources/builtinidentityprovider?view=graph-rest-1.0)
- [claimsMapping](https://learn.microsoft.com/graph/api/resources/claimsmapping?view=graph-rest-1.0)
- [entity](https://learn.microsoft.com/graph/api/resources/entity?view=graph-rest-1.0)
- [externalDomainName](https://learn.microsoft.com/graph/api/resources/externaldomainname?view=graph-rest-1.0)
- [identityprovider](https://learn.microsoft.com/graph/api/resources/identityprovider?view=graph-rest-1.0)
- [identityProviderBase](https://learn.microsoft.com/graph/api/resources/identityproviderbase?view=graph-rest-1.0)
- [oidcClientAuthentication](https://learn.microsoft.com/graph/api/resources/oidcclientauthentication?view=graph-rest-1.0)
- [oidcIdentityProvider](https://learn.microsoft.com/graph/api/resources/oidcidentityprovider?view=graph-rest-1.0)
- [oidcInboundClaimMappingOverride](https://learn.microsoft.com/graph/api/resources/oidcinboundclaimmappingoverride?view=graph-rest-1.0)
- [openIdConnectIdentityProvider](https://learn.microsoft.com/graph/api/resources/openidconnectidentityprovider?view=graph-rest-1.0)
- [openidconnectprovider](https://learn.microsoft.com/graph/api/resources/openidconnectprovider?view=graph-rest-1.0)
- [samlOrWsFedExternalDomainFederation](https://learn.microsoft.com/graph/api/resources/samlorwsfedexternaldomainfederation?view=graph-rest-1.0)
- [samlOrWsFedProvider](https://learn.microsoft.com/graph/api/resources/samlorwsfedprovider?view=graph-rest-1.0)
- [socialIdentityProvider](https://learn.microsoft.com/graph/api/resources/socialidentityprovider?view=graph-rest-1.0)
