# PublicKeyInfrastructure.ReadWrite.All

> Allows the application to read  and write certificate-based authentication configuration such as all public key infrastructures (PKI) and certificate authorities (CA) configured for the organization, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/PublicKeyInfrastructure.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write all certificate based authentication configurations
- Description: Allows the application to read and write certificate-based authentication configuration such as all public key infrastructures (PKI) and certificate authorities (CA) configured for the organization, without a signed-in user.
- ID: a2b63618-5350-462d-b1b3-ba6eb3684e26
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write certificate based authentication configurations
- Description: Allows the application to read  and write certificate-based authentication configuration such as all public key infrastructures (PKI) and certificate authorities (CA) configured for the organization, on behalf of the signed-in user.
- ID: 3591b7f3-dba8-4bad-b667-7a64bd4f2b83
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (11)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/directory/publicKeyInfrastructure/certificateBasedAuthConfigurations` | v1.0, beta | Application, Delegated |  | PublicKeyInfrastructure.Read.All (Application) | Get-MgDirectoryPublicKeyInfrastructureCertificateBasedAuthConfiguration, Get-MgBetaDirectoryPublicKeyInfrastructureCertificateBasedAuthConfiguration |
| POST | `/directory/publicKeyInfrastructure/certificateBasedAuthConfigurations` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDirectoryPublicKeyInfrastructureCertificateBasedAuthConfiguration, New-MgBetaDirectoryPublicKeyInfrastructureCertificateBasedAuthConfiguration |
| GET | `/directory/publicKeyInfrastructure/certificateBasedAuthConfigurations/{id}` | v1.0, beta | Application, Delegated |  | PublicKeyInfrastructure.Read.All (Application) | Get-MgDirectoryPublicKeyInfrastructureCertificateBasedAuthConfiguration, Get-MgBetaDirectoryPublicKeyInfrastructureCertificateBasedAuthConfiguration |
| PATCH | `/directory/publicKeyInfrastructure/certificateBasedAuthConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDirectoryPublicKeyInfrastructureCertificateBasedAuthConfiguration, Update-MgBetaDirectoryPublicKeyInfrastructureCertificateBasedAuthConfiguration |
| DELETE | `/directory/publicKeyInfrastructure/certificateBasedAuthConfigurations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDirectoryPublicKeyInfrastructureCertificateBasedAuthConfiguration, Remove-MgBetaDirectoryPublicKeyInfrastructureCertificateBasedAuthConfiguration |
| GET | `/directory/publicKeyInfrastructure/certificateBasedAuthConfigurations/{id}/certificateAuthorities` | v1.0, beta | Application, Delegated |  | PublicKeyInfrastructure.Read.All (Application) | Get-MgDirectoryPublicKeyInfrastructureCertificateBasedAuthConfigurationCertificateAuthority, Get-MgBetaDirectoryPublicKeyInfrastructureCertificateBasedAuthConfigurationCertificateAuthority |
| POST | `/directory/publicKeyInfrastructure/certificateBasedAuthConfigurations/{id}/certificateAuthorities` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgDirectoryPublicKeyInfrastructureCertificateBasedAuthConfigurationCertificateAuthority, New-MgBetaDirectoryPublicKeyInfrastructureCertificateBasedAuthConfigurationCertificateAuthority |
| GET | `/directory/publicKeyInfrastructure/certificateBasedAuthConfigurations/{id}/certificateAuthorities/{id}` | v1.0, beta | Application, Delegated |  | PublicKeyInfrastructure.Read.All (Application) | Get-MgDirectoryPublicKeyInfrastructureCertificateBasedAuthConfigurationCertificateAuthority, Get-MgBetaDirectoryPublicKeyInfrastructureCertificateBasedAuthConfigurationCertificateAuthority |
| PATCH | `/directory/publicKeyInfrastructure/certificateBasedAuthConfigurations/{id}/certificateAuthorities/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgDirectoryPublicKeyInfrastructureCertificateBasedAuthConfigurationCertificateAuthority, Update-MgBetaDirectoryPublicKeyInfrastructureCertificateBasedAuthConfigurationCertificateAuthority |
| DELETE | `/directory/publicKeyInfrastructure/certificateBasedAuthConfigurations/{id}/certificateAuthorities/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgDirectoryPublicKeyInfrastructureCertificateBasedAuthConfigurationCertificateAuthority, Remove-MgBetaDirectoryPublicKeyInfrastructureCertificateBasedAuthConfigurationCertificateAuthority |
| POST | `/directory/publicKeyInfrastructure/certificateBasedAuthConfigurations/{id}/upload` | v1.0, beta | Application, Delegated | Application, Delegated |  | Invoke-MgUploadDirectoryPublicKeyInfrastructureCertificateBasedAuthConfiguration, Invoke-MgBetaUploadDirectoryPublicKeyInfrastructureCertificateBasedAuthConfiguration |

## Data it exposes

- [certificateAuthorityDetail](https://learn.microsoft.com/graph/api/resources/certificateauthoritydetail?view=graph-rest-1.0)
- [certificateBasedAuthPki](https://learn.microsoft.com/graph/api/resources/certificatebasedauthpki?view=graph-rest-1.0)
