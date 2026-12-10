# OnPremisesPublishingProfiles.ReadWrite.All

> Allows the app to manage hybrid identity service configuration by creating, viewing, updating and deleting on-premises published resources, on-premises agents and agent groups, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/OnPremisesPublishingProfiles.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Manage on-premises published resources
- Description: Allows the app to create, view, update and delete on-premises published resources, on-premises agents and agent groups, as part of a hybrid identity configuration, without a signed in user.
- ID: 0b57845e-aa49-4e6f-8109-ce654fffa618
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Manage on-premises published resources
- Description: Allows the app to manage hybrid identity service configuration by creating, viewing, updating and deleting on-premises published resources, on-premises agents and agent groups, on behalf of the signed-in user.
- ID: 8c4d5184-71c2-4bf8-bb9d-bc3378c9ad42
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (14)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/onpremisespublishingprofiles/{id}/applicationSegments` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaOnPremisePublishingProfileApplicationSegment |
| PATCH | `/onpremisespublishingprofiles/{id}/applicationSegments/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/onPremisesPublishingProfiles/{id}/publishedResources` | beta | Delegated | Delegated |  | Get-MgBetaOnPremisePublishingProfilePublishedResource |
| POST | `/onPremisesPublishingProfiles/{id}/publishedResources` | beta | Delegated | Delegated |  | New-MgBetaOnPremisePublishingProfilePublishedResource |
| GET | `/onPremisesPublishingProfiles/{id}/publishedResources/{id}` | beta | Delegated | Delegated |  | Get-MgBetaOnPremisePublishingProfilePublishedResource |
| PATCH | `/onPremisesPublishingProfiles/{id}/publishedResources/{id}` | beta | Delegated | Delegated |  | Update-MgBetaOnPremisePublishingProfilePublishedResource |
| POST | `/onpremisespublishingprofiles/{id}/publishedresources/{id}/agentgroups` | beta | Delegated | Delegated |  | New-MgBetaOnPremisePublishingProfilePublishedResourceAgentGroup |
| DELETE | `/onpremisespublishingprofiles/{id}/publishedresources/{id}/agentgroups/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/onPremisesPublishingProfiles/{id}/publishedResources/{id}/agentGroups/{id}/$ref` | beta | Delegated | Delegated |  | Remove-MgBetaOnPremisePublishingProfilePublishedResourceAgentGroupOnPremiseAgentGroupByRef |
| POST | `/onPremisesPublishingProfiles/{id}/publishedResources/{id}/agentGroups/$ref` | beta | Delegated | Delegated |  | New-MgBetaOnPremisePublishingProfilePublishedResourceAgentGroupByRef |
| GET | `/onpremisespublishingprofiles/{id}/sensors` | beta | Delegated | Delegated |  | Get-MgBetaOnPremisePublishingProfileSensor |
| GET | `/onpremisespublishingprofiles/{id}/sensors/{id}` | beta | Delegated | Delegated |  | Get-MgBetaOnPremisePublishingProfileSensor |
| GET | `/onPremisesPublishingProfiles/privateAccess/sensors` | beta | Delegated | Delegated |  |  |
| GET | `/onPremisesPublishingProfiles/privateAccess/sensors/{id}` | beta | Delegated | Delegated |  |  |

## Data it exposes

- [onPremisesAgentGroup](https://learn.microsoft.com/graph/api/resources/onpremisesagentgroup?view=graph-rest-1.0)
- [privateAccessSensor](https://learn.microsoft.com/graph/api/resources/privateaccesssensor?view=graph-rest-1.0)
- [publishedResource](https://learn.microsoft.com/graph/api/resources/publishedresource?view=graph-rest-1.0)
