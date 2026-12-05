# UserAuthMethod-Phone.Read.All

> Allows the app to read phone authentication methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-Phone.Read.All.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read all users' phone authentication methods
- Description: Allows the app to read phone authentication methods of all users in your organization, without a signed-in user. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: f529a223-ea70-43ec-b268-5012de2fbaa2
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all users' phone authentication methods
- Description: Allows the app to read phone authentication methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 20cf4ae1-09b9-4d29-a6f8-43e1820ce60c
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/phoneMethods` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Phone.Read (Delegated) | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |
| GET | `/me/authentication/phoneMethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Phone.Read (Delegated) | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |
| GET | `/users/{id}/authentication/phonemethods` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Phone.Read (Delegated) | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |
| GET | `/users/{id}/authentication/phonemethods/{id}` | v1.0, beta | Application, Delegated | Application | UserAuthMethod-Phone.Read (Delegated) | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |

## Data it exposes

- [phoneAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/phoneauthenticationmethod?view=graph-rest-1.0)
