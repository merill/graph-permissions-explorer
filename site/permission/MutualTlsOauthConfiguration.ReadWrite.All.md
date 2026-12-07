# MutualTlsOauthConfiguration.ReadWrite.All

> Allows the app to read and update configuration used for OAuth 2.0 mutual-TLS client authentication, on behalf of the signed-in user. This includes adding and updating trusted certificate authorities.

Source: https://graphpermissions.merill.net/permission/MutualTlsOauthConfiguration.ReadWrite.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read and write all configurations used for mutual-TLS client authentication.
- Description: Allows the app to read and update configuration used for OAuth 2.0 mutual-TLS client authentication, without a signed-in user. This includes reading and updating trusted certificate authorities.
- ID: 78bbf8cf-07d8-45ba-b0eb-1a7b48efbcf1
- Admin consent required: Yes
- Microsoft privilege level: 4 (Critical)

### Delegated

- Display name: Read and write all configurations used for mutual-TLS client authentication.
- Description: Allows the app to read and update configuration used for OAuth 2.0 mutual-TLS client authentication, on behalf of the signed-in user. This includes adding and updating trusted certificate authorities.
- ID: a51115bc-f64f-498f-bcee-00dcd28f4a03
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/certificateAuthorities/mutualTlsOauthConfigurations` | beta | Application, Delegated |  | MutualTlsOauthConfiguration.Read.All (Application) |  |
| GET | `/directory/certificateAuthorities/mutualTlsOauthConfigurations` | beta | Application, Delegated | Application | MutualTlsOauthConfiguration.Read.All (Delegated) | Get-MgBetaDirectoryCertificateAuthorityMutualTlOauthConfiguration |
| POST | `/directory/certificateAuthorities/mutualTlsOauthConfigurations` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaDirectoryCertificateAuthorityMutualTlOauthConfiguration |
| PATCH | `/directory/certificateAuthorities/mutualTlsOauthConfigurations/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaDirectoryCertificateAuthorityMutualTlOauthConfiguration |
| DELETE | `/directory/certificateAuthorities/mutualTlsOauthConfigurations/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaDirectoryCertificateAuthorityMutualTlOauthConfiguration |

## Data it exposes

- [certificateAuthority](https://learn.microsoft.com/graph/api/resources/certificateauthority?view=graph-rest-1.0)
- [mutualTlsOauthConfiguration](https://learn.microsoft.com/graph/api/resources/mutualtlsoauthconfiguration?view=graph-rest-1.0)
