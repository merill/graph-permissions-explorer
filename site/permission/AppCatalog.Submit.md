# AppCatalog.Submit

> Allows the app to submit application packages to the catalog and cancel submissions that are pending review on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/AppCatalog.Submit.html
Data checked: 2026-12-05

## Permission types


### Delegated

- Display name: Submit application packages to the catalog and cancel pending submissions
- Description: Allows the app to submit application packages to the catalog and cancel submissions that are pending review on behalf of the signed-in user.
- ID: 3db89e36-7fa6-4012-b281-85f3d9d9fd2e
- Admin consent required: No
- Microsoft privilege level: 2 (Medium)

## APIs (12)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/appCatalogs/teamsApps` | v1.0, beta | Delegated | Delegated |  | Get-MgAppCatalogTeamApp, Get-MgBetaAppCatalogTeamApp |
| POST | `/appCatalogs/teamsApps` | v1.0, beta | Delegated | Delegated |  | New-MgAppCatalogTeamApp, New-MgBetaAppCatalogTeamApp |
| DELETE | `/appCatalogs/teamsApps/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgAppCatalogTeamApp, Remove-MgBetaAppCatalogTeamApp |
| POST | `/appCatalogs/teamsApps/{id}/appDefinitions` | v1.0, beta | Delegated | Delegated |  | New-MgAppCatalogTeamAppDefinition, New-MgBetaAppCatalogTeamAppDefinition |
| DELETE | `/appcatalogs/teamsapps/{id}/appdefinitions/{id}` | v1.0, beta | Delegated | Delegated |  | Remove-MgAppCatalogTeamAppDefinition, Remove-MgBetaAppCatalogTeamAppDefinition |
| GET | `/appCatalogs/teamsApps/{id}/appDefinitions/{id}/bot` | v1.0, beta | Delegated |  |  | Get-MgAppCatalogTeamAppDefinitionBot, Get-MgBetaAppCatalogTeamAppDefinitionBot |
| GET | `/appCatalogs/teamsApps/{id}/appDefinitions/{id}/colorIcon` | beta | Delegated |  |  | Get-MgBetaAppCatalogTeamAppDefinitionColorIcon |
| GET | `/appCatalogs/teamsApps/{id}/appDefinitions/{id}/colorIcon/hostedContent/` | beta | Delegated |  |  | Get-MgBetaAppCatalogTeamAppDefinitionColorIconHostedContent |
| GET | `/appCatalogs/teamsApps/{id}/appDefinitions/{id}/colorIcon/hostedContent/$value` | beta | Delegated |  |  |  |
| GET | `/appcatalogs/teamsapps/{id}/appdefinitions/{id}/outlineicon` | beta | Delegated |  |  | Get-MgBetaAppCatalogTeamAppDefinitionOutlineIcon |
| GET | `/appCatalogs/teamsApps/{id}/appDefinitions/{id}/outlineIcon/hostedContent/` | beta | Delegated |  |  | Get-MgBetaAppCatalogTeamAppDefinitionOutlineIconHostedContent |
| GET | `/appCatalogs/teamsApps/{id}/appDefinitions/{id}/outlineIcon/hostedContent/$value` | beta | Delegated |  |  |  |

## Data it exposes

- [teamsApp](https://learn.microsoft.com/graph/api/resources/teamsapp?view=graph-rest-1.0)
- [teamsAppDefinition](https://learn.microsoft.com/graph/api/resources/teamsappdefinition?view=graph-rest-1.0)
- [teamsAppIcon](https://learn.microsoft.com/graph/api/resources/teamsappicon?view=graph-rest-1.0)
- [teamworkBot](https://learn.microsoft.com/graph/api/resources/teamworkbot?view=graph-rest-1.0)
- [teamworkHostedContent](https://learn.microsoft.com/graph/api/resources/teamworkhostedcontent?view=graph-rest-1.0)
