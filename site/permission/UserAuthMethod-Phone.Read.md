# UserAuthMethod-Phone.Read

> Allows the app to read the signed-in user's phone authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-Phone.Read.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-05

## Permission types


### Delegated

- Display name: Read the signed-in user's phone authentication methods
- Description: Allows the app to read the signed-in user's phone authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 43dab3b9-e8b4-424d-8e13-6a2ad2a625fa
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/phoneMethods` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |
| GET | `/me/authentication/phoneMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |
| GET | `/users/{id}/authentication/phonemethods` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |
| GET | `/users/{id}/authentication/phonemethods/{id}` | v1.0, beta | Delegated | Delegated |  | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |

## Data it exposes

- [phoneAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/phoneauthenticationmethod?view=graph-rest-1.0)
