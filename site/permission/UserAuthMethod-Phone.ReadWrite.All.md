# UserAuthMethod-Phone.ReadWrite.All

> Allows the app to read and write Phone methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-Phone.ReadWrite.All.html
Last changed: 2026-12-05 (7 APIs added)
Data checked: 2026-12-26

## Permission types

### Application

- Display name: Read and write all users' phone methods
- Description: Allows the application to read and write phone methods of all users in your organization, without a signed-in user. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 6e85d483-7092-4375-babe-0a94a8213a58
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all users' phone methods.
- Description: Allows the app to read and write Phone methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 48c99302-9a24-4f27-a8a7-acef4debba14
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (15)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/me/authentication/phonemethods` | v1.0, beta | Delegated |  | UserAuthMethod-Phone.ReadWrite (Delegated) | New-MgUserAuthenticationPhoneMethod, New-MgBetaUserAuthenticationPhoneMethod |
| GET | `/me/authentication/phoneMethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Phone.Read.All (Application), UserAuthMethod-Phone.Read (Delegated) | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |
| PATCH | `/me/authentication/phonemethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-Phone.ReadWrite (Delegated) | Update-MgUserAuthenticationPhoneMethod, Update-MgBetaUserAuthenticationPhoneMethod |
| GET | `/me/authentication/phoneMethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Phone.Read.All (Application), UserAuthMethod-Phone.Read (Delegated) | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |
| DELETE | `/me/authentication/phoneMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Phone.ReadWrite (Delegated) | Remove-MgUserAuthenticationPhoneMethod, Remove-MgBetaUserAuthenticationPhoneMethod |
| POST | `/me/authentication/phoneMethods/{id}/disableSmsSignIn` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Phone.ReadWrite (Delegated) | Disable-MgUserAuthenticationPhoneMethodSmsSignIn |
| POST | `/me/authentication/phoneMethods/{id}/enableSmsSignIn` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Phone.ReadWrite (Delegated) | Enable-MgUserAuthenticationPhoneMethodSmsSignIn |
| GET | `/users/{id}/authentication/phonemethods` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Phone.Read.All (Application), UserAuthMethod-Phone.Read (Delegated) | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |
| POST | `/users/{id}/authentication/phoneMethods` | v1.0, beta | Application, Delegated | Application, Delegated |  | New-MgUserAuthenticationPhoneMethod, New-MgBetaUserAuthenticationPhoneMethod |
| GET | `/users/{id}/authentication/phonemethods/{id}` | v1.0, beta | Application, Delegated |  | UserAuthMethod-Phone.Read.All (Application), UserAuthMethod-Phone.Read (Delegated) | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |
| PUT | `/users/{id}/authentication/phonemethods/{id}` | v1.0, beta | Delegated | Delegated |  |  |
| DELETE | `/users/{id}/authentication/phonemethods/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Remove-MgUserAuthenticationPhoneMethod, Remove-MgBetaUserAuthenticationPhoneMethod |
| PATCH | `/users/{id}/authentication/phoneMethods/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Update-MgUserAuthenticationPhoneMethod, Update-MgBetaUserAuthenticationPhoneMethod |
| POST | `/users/{id}/authentication/phonemethods/{id}/disablesmssignin` | v1.0 | Application, Delegated | Application | UserAuthMethod-Phone.ReadWrite (Delegated) | Disable-MgUserAuthenticationPhoneMethodSmsSignIn |
| POST | `/users/{id}/authentication/phonemethods/{id}/enablesmssignin` | v1.0 | Application, Delegated | Application | UserAuthMethod-Phone.ReadWrite (Delegated) | Enable-MgUserAuthenticationPhoneMethodSmsSignIn |

## Data it exposes

- [phoneAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/phoneauthenticationmethod?view=graph-rest-1.0)
