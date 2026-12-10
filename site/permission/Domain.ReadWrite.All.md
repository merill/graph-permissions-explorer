# Domain.ReadWrite.All

> Allows the app to read and write all domain properties on behalf of the signed-in user. Also allows the app to add, verify and remove domains.

Source: https://graphpermissions.merill.net/permission/Domain.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write domains
- Description: Allows the app to read and write all domain properties without a signed in user.  Also allows the app to add,  verify and remove domains.
- ID: 7e05723c-0bb0-42da-be95-ae9f08a6e53c
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write domains
- Description: Allows the app to read and write all domain properties on behalf of the signed-in user. Also allows the app to add, verify and remove domains.
- ID: 0b5d694c-a244-4bde-86e6-eb5cd07730fe
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

## APIs (21)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| DELETE | `/directory/federationconfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDirectoryFederationConfiguration, Remove-MgBetaDirectoryFederationConfiguration |
| GET | `/directory/federationConfigurations/graph.samlOrWsFedExternalDomainFederation` | v1.0, beta | Application, Delegated |  | Domain.Read.All (Application) |  |
| GET | `/directory/federationConfigurations/graph.samlOrWsFedExternalDomainFederation?$filter=domains/any(x:x/ideq'domainName-value')` | v1.0, beta | Application, Delegated |  | Domain.Read.All (Application) |  |
| GET | `/domains` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDomain, Get-MgBetaDomain |
| POST | `/domains` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDomain, New-MgBetaDomain |
| GET | `/domains/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDomain, Get-MgBetaDomain |
| PATCH | `/domains/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDomain, Update-MgBetaDomain |
| DELETE | `/domains/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDomain, Remove-MgBetaDomain |
| GET | `/domains/{id}/domainNameReferences` | v1.0, beta | Application, Delegated |  | Domain.Read.All (Application) | Get-MgDomainNameReference, Get-MgBetaDomainNameReference |
| POST | `/domains/{id}/federationConfiguration` | v1.0, beta | Application, Delegated |  | Domain-InternalFederation.ReadWrite.All (Application) | New-MgDomainFederationConfiguration, New-MgBetaDomainFederationConfiguration |
| GET | `/domains/{id}/federationConfiguration/{id}` | v1.0, beta | Application, Delegated |  | Domain-InternalFederation.Read.All (Application) | Get-MgDomainFederationConfiguration, Get-MgBetaDomainFederationConfiguration |
| PATCH | `/domains/{id}/federationConfiguration/{id}` | v1.0, beta | Application, Delegated |  | Domain-InternalFederation.ReadWrite.All (Application) | Update-MgDomainFederationConfiguration, Update-MgBetaDomainFederationConfiguration |
| DELETE | `/domains/{id}/federationConfiguration/{id}` | v1.0, beta | Application, Delegated |  | Domain-InternalFederation.ReadWrite.All (Application) | Remove-MgDomainFederationConfiguration, Remove-MgBetaDomainFederationConfiguration |
| POST | `/domains/{id}/forceDelete` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgForceDomainDelete, Invoke-MgBetaForceDomainDelete |
| POST | `/domains/{id}/promote` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgPromoteDomain, Invoke-MgBetaPromoteDomain |
| GET | `/domains/{id}/rootDomain` | v1.0 | Application, Delegated |  | Domain.Read.All (Application) | Get-MgDomainRootDomain |
| GET | `/domains/{id}/serviceConfigurationRecords` | v1.0, beta | Application, Delegated |  | Domain.Read.All (Application) | Get-MgDomainServiceConfigurationRecord, Get-MgBetaDomainServiceConfigurationRecord |
| GET | `/domains/{id}/verificationDnsRecords` | v1.0, beta | Application, Delegated |  | Domain.Read.All (Application) | Get-MgDomainVerificationDnsRecord, Get-MgBetaDomainVerificationDnsRecord |
| POST | `/domains/{id}/verify` | v1.0, beta | Application, Delegated | Application, Delegated |  | Confirm-MgDomain, Confirm-MgBetaDomain |
| GET | `/domains/contoso.com/rootDomain` | beta | Application, Delegated |  | Domain.Read.All (Application) |  |
| DELETE | `directory/federationConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [domain](https://learn.microsoft.com/graph/api/resources/domain?view=graph-rest-1.0)
- [domainDnsRecord](https://learn.microsoft.com/graph/api/resources/domaindnsrecord?view=graph-rest-1.0)
- [externalDomainName](https://learn.microsoft.com/graph/api/resources/externaldomainname?view=graph-rest-1.0)
- [internalDomainFederation](https://learn.microsoft.com/graph/api/resources/internaldomainfederation?view=graph-rest-1.0)
- [samlOrWsFedExternalDomainFederation](https://learn.microsoft.com/graph/api/resources/samlorwsfedexternaldomainfederation?view=graph-rest-1.0)
- [samlOrWsFedProvider](https://learn.microsoft.com/graph/api/resources/samlorwsfedprovider?view=graph-rest-1.0)
- [signingCertificateUpdateStatus](https://learn.microsoft.com/graph/api/resources/signingcertificateupdatestatus?view=graph-rest-1.0)
