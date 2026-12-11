# TeamsAppInstallation.ReadSelectedForTeam.All

> Allows the app to read the selected Teams apps that are installed in any team, without a signed-in user. Does not give the ability to read application-specific settings.

Source: https://graphpermissions.merill.net/permission/TeamsAppInstallation.ReadSelectedForTeam.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read selected installed Teams apps in all teams
- Description: Allows the app to read the selected Teams apps that are installed in any team, without a signed-in user. Does not give the ability to read application-specific settings.
- ID: 93c6a289-70fd-489e-a053-6cf8f7d772f6
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/appcatalogs/teamsapps/{id}/appdefinitions/{id}/installations` | v1.0, beta | Application |  | TeamsAppInstallation.ManageSelectedForTeam.All (Application) |  |
