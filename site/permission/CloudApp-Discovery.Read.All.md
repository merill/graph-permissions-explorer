# CloudApp-Discovery.Read.All

> Allows the app to read details of discovered cloud apps in the organization, on behalf of the signed in user.

Source: https://graphpermissions.merill.net/permission/CloudApp-Discovery.Read.All.html
Last changed: 2026-12-16 (1 API added)
Data checked: 2026-12-26

## Permission types

### Application

- Display name: Read all discovered cloud applications data
- Description: Allows the app to read all details of discovered cloud apps in the organization, without a signed-in user.
- ID: 64a59178-dad3-4673-89db-84fdcd622fec
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read discovered cloud applications data
- Description: Allows the app to read details of discovered cloud apps in the organization, on behalf of the signed in user.
- ID: ad46d60e-1027-4b75-af88-7c14ccf43a19
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (9)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/dataDiscovery/cloudAppDiscovery/uploadedStreams` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityDataDiscoveryCloudAppDiscoveryUploadedStream |
| GET | `/security/dataDiscovery/cloudAppDiscovery/uploadedStreams/{id}/aggregatedAppsDetails` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/dataDiscovery/cloudAppDiscovery/uploadedStreams/{id}/aggregatedAppsDetails(period={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/dataDiscovery/cloudAppDiscovery/uploadedStreams/{id}/microsoft.graph.security.aggregatedAppsDetails(period=duration'{id}')` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/dataDiscovery/cloudAppDiscovery/uploadedStreams/{id}/microsoft.graph.security.aggregatedAppsDetails(period=duration'{id}')/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/dataDiscovery/cloudAppDiscovery/uploadedStreams/{id}/microsoft.graph.security.aggregatedAppsDetails(period=duration'{id}')/{id}/appInfo` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/dataDiscovery/cloudAppDiscovery/uploadedStreams/{id}/microsoft.graph.security.aggregatedAppsDetails(period=duration'{id}')/{id}/devices` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/dataDiscovery/cloudAppDiscovery/uploadedStreams/{id}/microsoft.graph.security.aggregatedAppsDetails(period=duration'{id}')/{id}/ipAddresses` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/dataDiscovery/cloudAppDiscovery/uploadedStreams/{id}/microsoft.graph.security.aggregatedAppsDetails(period=duration'{id}')/{id}/users` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [cloudAppDiscoveryReport](https://learn.microsoft.com/graph/api/resources/security-cloudappdiscoveryreport?view=graph-rest-1.0)
- [discoveredCloudAppDetail](https://learn.microsoft.com/graph/api/resources/security-discoveredcloudappdetail?view=graph-rest-1.0)
- [discoveredCloudAppDevice](https://learn.microsoft.com/graph/api/resources/security-discoveredcloudappdevice?view=graph-rest-1.0)
- [discoveredCloudAppInfo](https://learn.microsoft.com/graph/api/resources/security-discoveredcloudappinfo?view=graph-rest-1.0)
- [discoveredCloudAppIPAddress](https://learn.microsoft.com/graph/api/resources/security-discoveredcloudappipaddress?view=graph-rest-1.0)
- [discoveredCloudAppUser](https://learn.microsoft.com/graph/api/resources/security-discoveredcloudappuser?view=graph-rest-1.0)
- [endpointDiscoveredCloudAppDetail](https://learn.microsoft.com/graph/api/resources/security-endpointdiscoveredcloudappdetail?view=graph-rest-1.0)
