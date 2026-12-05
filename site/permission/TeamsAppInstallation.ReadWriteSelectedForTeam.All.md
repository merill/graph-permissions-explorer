# TeamsAppInstallation.ReadWriteSelectedForTeam.All

> Allows the app to read, install, upgrade, and uninstall selected Teams apps in any team, without a signed-in user. Does not give the ability to read application-specific settings.

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.ReadWriteSelectedForTeam.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Manage selected installed Teams apps in all teams
- Description: Allows the app to read, install, upgrade, and uninstall selected Teams apps in any team, without a signed-in user. Does not give the ability to read application-specific settings.
- ID: 7b5823ae-d0f2-424d-b90c-d843ffada7d9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/appcatalogs/teamsapps/{id}/appdefinitions/{id}/installations` | v1.0, beta | Application |  | TeamsAppInstallation.ManageSelectedForTeam.All (Application) |  |
