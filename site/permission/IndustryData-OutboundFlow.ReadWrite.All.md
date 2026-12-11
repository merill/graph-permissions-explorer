# IndustryData-OutboundFlow.ReadWrite.All

> Allows the app to read and write outbound data flows on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IndustryData-OutboundFlow.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Manage outbound flow definitions
- Description: Allows the app to read and write outbound data flows without a signed-in user.
- ID: 24a65b4a-e501-47e2-8849-d679517887f0
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: Manage outbound flow definitions
- Description: Allows the app to read and write outbound data flows on behalf of the signed-in user.
- ID: aeb68e0b-e562-4a1f-b6dd-3484ad0cbb4b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (20)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/external/industrydata/outbounddatalakeflows` | beta | Delegated |  | IndustryData-OutboundFlow.Read.All (Delegated) |  |
| POST | `/external/industrydata/outbounddatalakeflows` | beta | Delegated | Delegated |  |  |
| DELETE | `/external/industrydata/outbounddatalakeflows/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/external/industryData/outboundProvisioningFlowSets` | beta | Delegated |  | IndustryData-OutboundFlow.Read.All (Delegated) | Get-MgBetaExternalIndustryDataOutboundProvisioningFlowSet |
| POST | `/external/industryData/OutboundProvisioningFlowSets` | beta | Delegated | Delegated |  | New-MgBetaExternalIndustryDataOutboundProvisioningFlowSet |
| GET | `/external/industryData/outboundProvisioningFlowSets/{id}` | beta | Delegated |  | IndustryData-OutboundFlow.Read.All (Delegated) | Get-MgBetaExternalIndustryDataOutboundProvisioningFlowSet |
| PATCH | `/external/industryData/outboundProvisioningFlowSets/{id}` | beta | Delegated | Delegated |  | Update-MgBetaExternalIndustryDataOutboundProvisioningFlowSet |
| DELETE | `/external/industryData/outboundProvisioningFlowSets/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaExternalIndustryDataOutboundProvisioningFlowSet |
| GET | `/external/industrydata/outboundprovisioningflowsets/{id}/educationprovisioningflows` | beta | Delegated |  | IndustryData-OutboundFlow.Read.All (Delegated) |  |
| POST | `/external/industrydata/outboundprovisioningflowsets/{id}/educationprovisioningflows` | beta | Delegated | Delegated |  |  |
| GET | `/external/industrydata/outboundprovisioningflowsets/{id}/educationprovisioningflows/{id}` | beta | Delegated |  | IndustryData-OutboundFlow.Read.All (Delegated) |  |
| PATCH | `/external/industrydata/outboundprovisioningflowsets/{id}/educationprovisioningflows/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/external/industrydata/outboundprovisioningflowsets/{id}/educationprovisioningflows/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/external/industrydata/outboundprovisioningflowsets/{id}/educationprovisioningflows/{id}/reset` | beta | Delegated | Delegated |  |  |
| GET | `/external/industryData/outboundProvisioningFlowSets/{id}/provisioningFlows` | beta | Application, Delegated |  | IndustryData-OutboundFlow.Read.All (Application) | Get-MgBetaExternalIndustryDataOutboundProvisioningFlowSetProvisioningFlow |
| POST | `/external/industryData/outboundProvisioningFlowSets/{id}/provisioningFlows` | beta | Application, Delegated | Application, Delegated |  | New-MgBetaExternalIndustryDataOutboundProvisioningFlowSetProvisioningFlow |
| GET | `/external/industryData/OutboundProvisioningFlowSets/{id}/provisioningFlows/{id}` | beta | Application, Delegated |  | IndustryData-OutboundFlow.Read.All (Application) | Get-MgBetaExternalIndustryDataOutboundProvisioningFlowSetProvisioningFlow |
| PATCH | `/external/industryData/OutboundProvisioningFlowSets/{id}/provisioningFlows/{id}` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaExternalIndustryDataOutboundProvisioningFlowSetProvisioningFlow |
| DELETE | `/external/industryData/OutboundProvisioningFlowSets/{id}/provisioningFlows/{id}` | beta | Application, Delegated | Application, Delegated |  | Remove-MgBetaExternalIndustryDataOutboundProvisioningFlowSetProvisioningFlow |
| POST | `/external/industryData/outboundProvisioningFlowSets/{id}/provisioningFlows/{id}/reset` | beta | Application, Delegated | Application, Delegated |  | Reset-MgBetaExternalIndustryDataOutboundProvisioningFlowSetProvisioningFlow |

## Data it exposes

- [administrativeUnitProvisioningFlow](https://learn.microsoft.com/graph/api/resources/industrydata-administrativeunitprovisioningflow?view=graph-rest-1.0)
- [adminUnitCreationOptions](https://learn.microsoft.com/graph/api/resources/industrydata-adminunitcreationoptions?view=graph-rest-1.0)
- [classGroupConfiguration](https://learn.microsoft.com/graph/api/resources/industrydata-classgroupconfiguration?view=graph-rest-1.0)
- [classGroupProvisioningFlow](https://learn.microsoft.com/graph/api/resources/industrydata-classgroupprovisioningflow?view=graph-rest-1.0)
- [filter](https://learn.microsoft.com/graph/api/resources/industrydata-filter?view=graph-rest-1.0)
- [outboundProvisioningFlowSet](https://learn.microsoft.com/graph/api/resources/industrydata-outboundprovisioningflowset?view=graph-rest-1.0)
- [provisioningFlow](https://learn.microsoft.com/graph/api/resources/industrydata-provisioningflow?view=graph-rest-1.0)
- [securityGroupCreationOptions](https://learn.microsoft.com/graph/api/resources/industrydata-securitygroupcreationoptions?view=graph-rest-1.0)
- [securityGroupProvisioningFlow](https://learn.microsoft.com/graph/api/resources/industrydata-securitygroupprovisioningflow?view=graph-rest-1.0)
- [userCreationOptions](https://learn.microsoft.com/graph/api/resources/industrydata-usercreationoptions?view=graph-rest-1.0)
- [userManagementOptions](https://learn.microsoft.com/graph/api/resources/industrydata-usermanagementoptions?view=graph-rest-1.0)
- [userProvisioningFlow](https://learn.microsoft.com/graph/api/resources/industrydata-userprovisioningflow?view=graph-rest-1.0)
