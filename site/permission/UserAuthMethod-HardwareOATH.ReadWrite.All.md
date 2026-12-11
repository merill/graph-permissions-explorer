# UserAuthMethod-HardwareOATH.ReadWrite.All

> Allows the app to read and write HardwareOATH authentication methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-HardwareOATH.ReadWrite.All.html
Last changed: 2026-12-05 (8 APIs added)
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write all users' HardwareOATH authentication methods
- Description: Allows the application to read and write HardwareOATH authentication methods of all users in your organization, without a signed-in user. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 7e9ebcc1-90aa-4471-8051-e68d6b4e9c89
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all users' HardwareOATH methods.
- Description: Allows the app to read and write HardwareOATH authentication methods of all users in your organization that the signed-in user has access to. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: 480643f2-a162-43c5-a670-dc1494fc911b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (16)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/hardwareOathMethods` | beta | Delegated |  | UserAuthenticationMethod.Read (Delegated) | Get-MgBetaUserAuthenticationHardwareOathMethod |
| POST | `/me/authentication/hardwareOathMethods` | beta | Delegated |  | UserAuthenticationMethod.ReadWrite (Delegated) | New-MgBetaUserAuthenticationHardwareOathMethod |
| GET | `/me/authentication/hardwareOathMethods/{id}` | beta | Delegated |  | UserAuthenticationMethod.Read (Delegated) | Get-MgBetaUserAuthenticationHardwareOathMethod |
| DELETE | `/me/authentication/hardwareOathMethods/{id}` | beta | Delegated |  | UserAuthenticationMethod.ReadWrite (Delegated) | Remove-MgBetaUserAuthenticationHardwareOathMethod |
| POST | `/me/authentication/hardwareOathMethods/{id}/activate` | beta | Delegated |  | UserAuthenticationMethod.ReadWrite (Delegated) | Initialize-MgBetaUserAuthenticationHardwareOathMethod |
| POST | `/me/authentication/hardwareOathMethods/assignAndActivate` | beta | Delegated |  | UserAuthenticationMethod.ReadWrite (Delegated) | Set-MgBetaUserAuthenticationHardwareOathMethodAndActivate |
| POST | `/me/authentication/hardwareOathMethods/assignAndActivateBySerialNumber` | beta | Delegated |  | UserAuthenticationMethod.ReadWrite (Delegated) | Set-MgBetaUserAuthenticationHardwareOathMethodAndActivateBySerialNumber |
| POST | `/me/authentication/hardwareOathMethods/deactivate` | beta | Delegated |  | UserAuthMethod-HardwareOATH.ReadWrite (Delegated) |  |
| GET | `/users/{id}/authentication/hardwareOathMethods` | beta | Application, Delegated |  | UserAuthMethod-HardwareOATH.Read.All (Application), UserAuthMethod-HardwareOATH.Read (Delegated) | Get-MgBetaUserAuthenticationHardwareOathMethod |
| POST | `/users/{id}/authentication/hardwareOathMethods` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaUserAuthenticationHardwareOathMethod |
| GET | `/users/{id}/authentication/hardwareOathMethods/{id}` | beta | Application, Delegated |  | UserAuthMethod-HardwareOATH.Read.All (Application), UserAuthMethod-HardwareOATH.Read (Delegated) | Get-MgBetaUserAuthenticationHardwareOathMethod |
| DELETE | `/users/{id}/authentication/hardwareOathMethods/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaUserAuthenticationHardwareOathMethod |
| POST | `/users/{id}/authentication/hardwareOathMethods/{id}/activate` | beta | Application, Delegated | Application | UserAuthMethod-HardwareOATH.ReadWrite (Delegated) | Initialize-MgBetaUserAuthenticationHardwareOathMethod |
| POST | `/users/{id}/authentication/hardwareOathMethods/assignAndActivate` | beta | Application, Delegated | Application | UserAuthMethod-HardwareOATH.ReadWrite (Delegated) | Set-MgBetaUserAuthenticationHardwareOathMethodAndActivate |
| POST | `/users/{id}/authentication/hardwareOathMethods/assignAndActivateBySerialNumber` | beta | Application, Delegated | Application | UserAuthMethod-HardwareOATH.ReadWrite (Delegated) | Set-MgBetaUserAuthenticationHardwareOathMethodAndActivateBySerialNumber |
| POST | `/users/{id}/authentication/hardwareOathMethods/deactivate` | beta | Application, Delegated | Application | UserAuthMethod-HardwareOATH.ReadWrite (Delegated) |  |
