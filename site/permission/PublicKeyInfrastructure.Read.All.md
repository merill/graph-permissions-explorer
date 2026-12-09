# PublicKeyInfrastructure.Read.All

> Allows the application to read certificate-based authentication configuration such as all public key infrastructures (PKI) and certificate authorities (CA) configured for the organization, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/PublicKeyInfrastructure.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all certificate based authentication configurations
- Description: Allows the application to read  certificate-based authentication configuration such as all public key infrastructures (PKI) and certificate authorities (CA) configured for the organization, without a signed-in user.
- ID: 214fda0c-514a-4650-b037-b562b1a66124
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read certificate based authentication configurations
- Description: Allows the application to read certificate-based authentication configuration such as all public key infrastructures (PKI) and certificate authorities (CA) configured for the organization, on behalf of the signed-in user.
- ID: 04a4b2a2-3f26-4fc8-87ee-9c46e68db175
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (17)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/deletedItems/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItem, Get-MgBetaDirectoryDeletedItem |
| DELETE | `/directory/deletedItems/{id}` | v1.0, beta | Application, Delegated | Delegated |  | Remove-MgDirectoryDeletedItem, Remove-MgBetaDirectoryDeletedItem |
| POST | `/directory/deletedItems/{id}/restore` | v1.0, beta | Application, Delegated | Delegated |  | Restore-MgDirectoryDeletedItem, Restore-MgBetaDirectoryDeletedItem |
| GET | `/directory/deletedItems/microsoft.graph.administrativeUnit` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsAdministrativeUnit, Get-MgBetaDirectoryDeletedItemAsAdministrativeUnit |
| GET | `/directory/deletedItems/microsoft.graph.application` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsApplication, Get-MgBetaDirectoryDeletedItemAsApplication |
| GET | `/directory/deletedItems/microsoft.graph.certificateAuthorityDetail` | v1.0, beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.certificateBasedAuthPki` | v1.0, beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.device` | beta | Application, Delegated | Delegated |  | Get-MgBetaDirectoryDeletedItemAsDevice |
| GET | `/directory/deletedItems/microsoft.graph.externalUserProfile` | beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.group` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsGroup, Get-MgBetaDirectoryDeletedItemAsGroup |
| GET | `/directory/deletedItems/microsoft.graph.pendingExternalUserProfile` | beta | Application, Delegated | Delegated |  |  |
| GET | `/directory/deletedItems/microsoft.graph.servicePrincipal` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsServicePrincipal, Get-MgBetaDirectoryDeletedItemAsServicePrincipal |
| GET | `/directory/deletedItems/microsoft.graph.user` | v1.0, beta | Application, Delegated | Delegated |  | Get-MgDirectoryDeletedItemAsUser, Get-MgBetaDirectoryDeletedItemAsUser |
| GET | `/directory/publicKeyInfrastructure/certificateBasedAuthConfigurations` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryPublicKeyInfrastructureCertificateBasedAuthConfiguration, Get-MgBetaDirectoryPublicKeyInfrastructureCertificateBasedAuthConfiguration |
| GET | `/directory/publicKeyInfrastructure/certificateBasedAuthConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryPublicKeyInfrastructureCertificateBasedAuthConfiguration, Get-MgBetaDirectoryPublicKeyInfrastructureCertificateBasedAuthConfiguration |
| GET | `/directory/publicKeyInfrastructure/certificateBasedAuthConfigurations/{id}/certificateAuthorities` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryPublicKeyInfrastructureCertificateBasedAuthConfigurationCertificateAuthority, Get-MgBetaDirectoryPublicKeyInfrastructureCertificateBasedAuthConfigurationCertificateAuthority |
| GET | `/directory/publicKeyInfrastructure/certificateBasedAuthConfigurations/{id}/certificateAuthorities/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgDirectoryPublicKeyInfrastructureCertificateBasedAuthConfigurationCertificateAuthority, Get-MgBetaDirectoryPublicKeyInfrastructureCertificateBasedAuthConfigurationCertificateAuthority |

## Data it exposes

- [administrativeUnit](https://learn.microsoft.com/graph/api/resources/administrativeunit?view=graph-rest-1.0)
- [agentIdentity](https://learn.microsoft.com/graph/api/resources/agentidentity?view=graph-rest-1.0)
- [agentIdentityBlueprint](https://learn.microsoft.com/graph/api/resources/agentidentityblueprint?view=graph-rest-1.0)
- [agentIdentityBlueprintPrincipal](https://learn.microsoft.com/graph/api/resources/agentidentityblueprintprincipal?view=graph-rest-1.0)
- [agentUser](https://learn.microsoft.com/graph/api/resources/agentuser?view=graph-rest-1.0)
- [application](https://learn.microsoft.com/graph/api/resources/application?view=graph-rest-1.0)
- [certificateAuthorityDetail](https://learn.microsoft.com/graph/api/resources/certificateauthoritydetail?view=graph-rest-1.0)
- [certificateBasedAuthPki](https://learn.microsoft.com/graph/api/resources/certificatebasedauthpki?view=graph-rest-1.0)
- [device](https://learn.microsoft.com/graph/api/resources/device?view=graph-rest-1.0)
- [directory](https://learn.microsoft.com/graph/api/resources/directory?view=graph-rest-1.0)
- [directoryObject](https://learn.microsoft.com/graph/api/resources/directoryobject?view=graph-rest-1.0)
- [externalUserProfile](https://learn.microsoft.com/graph/api/resources/externaluserprofile?view=graph-rest-1.0)
- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [pendingExternalUserProfile](https://learn.microsoft.com/graph/api/resources/pendingexternaluserprofile?view=graph-rest-1.0)
- [servicePrincipal](https://learn.microsoft.com/graph/api/resources/serviceprincipal?view=graph-rest-1.0)
- [user](https://learn.microsoft.com/graph/api/resources/user?view=graph-rest-1.0)
