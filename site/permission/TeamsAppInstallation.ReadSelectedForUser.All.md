# TeamsAppInstallation.ReadSelectedForUser.All

> Allows an app to read, install, upgrade, and uninstall selected apps to any user, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.ReadSelectedForUser.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read selected installed Teams apps for all users
- Description: Allows an app to read, install, upgrade, and uninstall selected apps to any user, without a signed-in user.
- ID: 44fb0e7c-1f9a-47f1-bb9e-7f92d48ed288
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/appcatalogs/teamsapps/{id}/appdefinitions/{id}/installations` | v1.0, beta | Application |  | TeamsAppInstallation.ManageSelectedForTeam.All (Application) |  |
