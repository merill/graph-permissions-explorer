# UserAuthMethod-Phone.ReadWrite

> Allows the app to read and write the signed-in user's phone authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-Phone.ReadWrite.html
Data checked: 2026-12-05

## Permission types


### Delegated

- Display name: Read and write the signed-in user's phone authentication methods
- Description: Allows the app to read and write the signed-in user's phone authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 6c4aad61-f76b-46ad-a22c-57d4d3d962af
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/phoneMethods` | v1.0, beta | Delegated |  | UserAuthMethod-Phone.Read (Delegated) | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |
| GET | `/me/authentication/phoneMethods/{id}` | v1.0, beta | Delegated |  | UserAuthMethod-Phone.Read (Delegated) | Get-MgUserAuthenticationPhoneMethod, Get-MgBetaUserAuthenticationPhoneMethod |
| DELETE | `/me/authentication/phoneMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgUserAuthenticationPhoneMethod, Remove-MgBetaUserAuthenticationPhoneMethod |
| POST | `/me/authentication/phoneMethods/{id}/disableSmsSignIn` | v1.0, beta | Delegated | Delegated |  | Disable-MgUserAuthenticationPhoneMethodSmsSignIn |
| POST | `/me/authentication/phoneMethods/{id}/enableSmsSignIn` | v1.0, beta | Delegated | Delegated |  | Enable-MgUserAuthenticationPhoneMethodSmsSignIn |
| POST | `/users/{id}/authentication/phoneMethods` | v1.0, beta | Delegated | Delegated |  | New-MgUserAuthenticationPhoneMethod, New-MgBetaUserAuthenticationPhoneMethod |
| PATCH | `/users/{id}/authentication/phoneMethods/{id}` | v1.0, beta | Delegated | Delegated |  | Update-MgUserAuthenticationPhoneMethod, Update-MgBetaUserAuthenticationPhoneMethod |

## Data it exposes

- [phoneAuthenticationMethod](https://learn.microsoft.com/graph/api/resources/phoneauthenticationmethod?view=graph-rest-1.0)
