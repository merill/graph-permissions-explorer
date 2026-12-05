# AppCatalog.Read.All

> Allows the app to read the apps in the app catalogs.

Source: https://graphpermissions.merill.net/permission/AppCatalog.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read all app catalogs
- Description: Allows the app to read apps in the app catalogs without a signed-in user.
- ID: e12dae10-5a57-4817-b79d-dfbec5348930
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all app catalogs
- Description: Allows the app to read the apps in the app catalogs.
- ID: 88e58d74-d3df-44f3-ad47-e89edf4472e4
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (8)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/appCatalogs/teamsApps` | v1.0, beta | Application, Delegated | Application | AppCatalog.Submit (Delegated) | Get-MgAppCatalogTeamApp, Get-MgBetaAppCatalogTeamApp |
| GET | `/appCatalogs/teamsApps/{id}/appDefinitions/{id}/bot` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgAppCatalogTeamAppDefinitionBot, Get-MgBetaAppCatalogTeamAppDefinitionBot |
| GET | `/appCatalogs/teamsApps/{id}/appDefinitions/{id}/colorIcon` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAppCatalogTeamAppDefinitionColorIcon |
| GET | `/appCatalogs/teamsApps/{id}/appDefinitions/{id}/colorIcon/hostedContent/` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAppCatalogTeamAppDefinitionColorIconHostedContent |
| GET | `/appCatalogs/teamsApps/{id}/appDefinitions/{id}/colorIcon/hostedContent/$value` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/appcatalogs/teamsapps/{id}/appdefinitions/{id}/outlineicon` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAppCatalogTeamAppDefinitionOutlineIcon |
| GET | `/appCatalogs/teamsApps/{id}/appDefinitions/{id}/outlineIcon/hostedContent/` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaAppCatalogTeamAppDefinitionOutlineIconHostedContent |
| GET | `/appCatalogs/teamsApps/{id}/appDefinitions/{id}/outlineIcon/hostedContent/$value` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppDefinition](https://learn.microsoft.com/graph/api/resources/teamsappdefinition?view=graph-rest-1.0)
- [teamsAppIcon](https://learn.microsoft.com/graph/api/resources/teamsappicon?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
- [teamworkHostedContent](https://learn.microsoft.com/graph/api/resources/teamworkhostedcontent?view=graph-rest-1.0)
