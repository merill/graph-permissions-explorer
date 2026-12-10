# UserAuthMethod-HardwareOATH.ReadWrite

> Allows the app to read and write the signed-in user's HardwareOATH authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-HardwareOATH.ReadWrite.html
Last changed: 2026-12-05 (8 APIs added)
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Read and write the signed-in user's HardwareOATH authentication methods
- Description: Allows the app to read and write the signed-in user's HardwareOATH authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 147ca97b-6686-4849-b37e-09d9b5ad45fc
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (16)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/hardwareOathMethods` | beta | Delegated |  | UserAuthenticationMethod.Read (Delegated) | Get-MgBetaUserAuthenticationHardwareOathMethod |
| POST | `/me/authentication/hardwareOathMethods` | beta | Delegated | Delegated |  | New-MgBetaUserAuthenticationHardwareOathMethod |
| GET | `/me/authentication/hardwareOathMethods/{id}` | beta | Delegated |  | UserAuthenticationMethod.Read (Delegated) | Get-MgBetaUserAuthenticationHardwareOathMethod |
| DELETE | `/me/authentication/hardwareOathMethods/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserAuthenticationHardwareOathMethod |
| POST | `/me/authentication/hardwareOathMethods/{id}/activate` | beta | Delegated | Delegated |  | Initialize-MgBetaUserAuthenticationHardwareOathMethod |
| POST | `/me/authentication/hardwareOathMethods/assignAndActivate` | beta | Delegated | Delegated |  | Set-MgBetaUserAuthenticationHardwareOathMethodAndActivate |
| POST | `/me/authentication/hardwareOathMethods/assignAndActivateBySerialNumber` | beta | Delegated | Delegated |  | Set-MgBetaUserAuthenticationHardwareOathMethodAndActivateBySerialNumber |
| POST | `/me/authentication/hardwareOathMethods/deactivate` | beta | Delegated | Delegated |  |  |
| GET | `/users/{id}/authentication/hardwareOathMethods` | beta | Delegated |  | UserAuthMethod-HardwareOATH.Read (Delegated) | Get-MgBetaUserAuthenticationHardwareOathMethod |
| POST | `/users/{id}/authentication/hardwareOathMethods` | beta | Delegated | Delegated |  | New-MgBetaUserAuthenticationHardwareOathMethod |
| GET | `/users/{id}/authentication/hardwareOathMethods/{id}` | beta | Delegated |  | UserAuthMethod-HardwareOATH.Read (Delegated) | Get-MgBetaUserAuthenticationHardwareOathMethod |
| DELETE | `/users/{id}/authentication/hardwareOathMethods/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaUserAuthenticationHardwareOathMethod |
| POST | `/users/{id}/authentication/hardwareOathMethods/{id}/activate` | beta | Delegated | Delegated |  | Initialize-MgBetaUserAuthenticationHardwareOathMethod |
| POST | `/users/{id}/authentication/hardwareOathMethods/assignAndActivate` | beta | Delegated | Delegated |  | Set-MgBetaUserAuthenticationHardwareOathMethodAndActivate |
| POST | `/users/{id}/authentication/hardwareOathMethods/assignAndActivateBySerialNumber` | beta | Delegated | Delegated |  | Set-MgBetaUserAuthenticationHardwareOathMethodAndActivateBySerialNumber |
| POST | `/users/{id}/authentication/hardwareOathMethods/deactivate` | beta | Delegated | Delegated |  |  |
