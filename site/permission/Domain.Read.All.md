# Domain.Read.All

> Allows the app to read all domain properties on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/Domain.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read domains
- Description: Allows the app to read all domain properties without a signed-in user.
- ID: dbb9058a-0e50-45d7-ae91-66909b5d4664
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read domains.
- Description: Allows the app to read all domain properties on behalf of the signed-in user.
- ID: 2f9ee017-59c1-4f1d-9472-bd5529a7b311
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/federationConfigurations/graph.samlOrWsFedExternalDomainFederation` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/directory/federationConfigurations/graph.samlOrWsFedExternalDomainFederation?$filter=domains/any(x:x/ideq'domainName-value')` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/domains` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDomain, Get-MgBetaDomain |
| GET | `/domains/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDomain, Get-MgBetaDomain |
| GET | `/domains/{id}/domainNameReferences` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDomainNameReference, Get-MgBetaDomainNameReference |
| GET | `/domains/{id}/federationConfiguration/{id}` | v1.0, beta | Application, Delegated |  | Domain-InternalFederation.Read.All (Application) | Get-MgDomainFederationConfiguration, Get-MgBetaDomainFederationConfiguration |
| GET | `/domains/{id}/rootDomain` | v1.0 | Application, Delegated | Application, Delegated |  | Get-MgDomainRootDomain |
| GET | `/domains/{id}/serviceConfigurationRecords` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDomainServiceConfigurationRecord, Get-MgBetaDomainServiceConfigurationRecord |
| GET | `/domains/{id}/verificationDnsRecords` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDomainVerificationDnsRecord, Get-MgBetaDomainVerificationDnsRecord |
| GET | `/domains/contoso.com/rootDomain` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [domain](https://learn.microsoft.com/graph/api/resources/domain?view=graph-rest-1.0)
- [domainDnsRecord](https://learn.microsoft.com/graph/api/resources/domaindnsrecord?view=graph-rest-1.0)
- [externalDomainName](https://learn.microsoft.com/graph/api/resources/externaldomainname?view=graph-rest-1.0)
- [internalDomainFederation](https://learn.microsoft.com/graph/api/resources/internaldomainfederation?view=graph-rest-1.0)
- [samlOrWsFedExternalDomainFederation](https://learn.microsoft.com/graph/api/resources/samlorwsfedexternaldomainfederation?view=graph-rest-1.0)
