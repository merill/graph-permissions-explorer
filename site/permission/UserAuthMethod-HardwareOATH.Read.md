# UserAuthMethod-HardwareOATH.Read

> Allows the app to read the signed-in user's HardwareOATH authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.

Source: https://graphpermissions.merill.net/permission/UserAuthMethod-HardwareOATH.Read.html
Last changed: 2026-12-05 (2 APIs added)
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Read the signed-in user's HardwareOATH authentication methods
- Description: Allows the app to read the signed-in user's HardwareOATH authentication methods. This does not allow the app to see secret information like passwords, or to sign-in or otherwise use the authentication methods.
- ID: ccd2eb40-8874-44e6-8f96-335908b3cfdb
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/me/authentication/hardwareOathMethods` | beta | Delegated | Delegated |  | Get-MgBetaUserAuthenticationHardwareOathMethod |
| GET | `/me/authentication/hardwareOathMethods/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserAuthenticationHardwareOathMethod |
| GET | `/users/{id}/authentication/hardwareOathMethods` | beta | Delegated | Delegated |  | Get-MgBetaUserAuthenticationHardwareOathMethod |
| GET | `/users/{id}/authentication/hardwareOathMethods/{id}` | beta | Delegated | Delegated |  | Get-MgBetaUserAuthenticationHardwareOathMethod |
