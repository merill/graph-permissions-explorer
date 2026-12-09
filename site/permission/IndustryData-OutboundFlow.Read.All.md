# IndustryData-OutboundFlow.Read.All

> Allows the app to read outbound data flows on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/IndustryData-OutboundFlow.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: View outbound flow definitions
- Description: Allows the app to read outbound data flows without a signed-in user.
- ID: 61d0354c-5d88-483c-b974-a37ec3395a2c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: View outbound flow definitions
- Description: Allows the app to read outbound data flows on behalf of the signed-in user.
- ID: 4741a003-8952-4be4-9217-33a0ac327122
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/external/industrydata/outbounddatalakeflows` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/external/industryData/outboundProvisioningFlowSets` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataOutboundProvisioningFlowSet |
| GET | `/external/industryData/outboundProvisioningFlowSets/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataOutboundProvisioningFlowSet |
| GET | `/external/industrydata/outboundprovisioningflowsets/{id}/educationprovisioningflows` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/external/industrydata/outboundprovisioningflowsets/{id}/educationprovisioningflows/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/external/industryData/outboundProvisioningFlowSets/{id}/provisioningFlows` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataOutboundProvisioningFlowSetProvisioningFlow |
| GET | `/external/industryData/OutboundProvisioningFlowSets/{id}/provisioningFlows/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaExternalIndustryDataOutboundProvisioningFlowSetProvisioningFlow |

## Data it exposes

- [administrativeUnitProvisioningFlow](https://learn.microsoft.com/graph/api/resources/industrydata-administrativeunitprovisioningflow?view=graph-rest-1.0)
- [classGroupProvisioningFlow](https://learn.microsoft.com/graph/api/resources/industrydata-classgroupprovisioningflow?view=graph-rest-1.0)
- [outboundProvisioningFlowSet](https://learn.microsoft.com/graph/api/resources/industrydata-outboundprovisioningflowset?view=graph-rest-1.0)
- [provisioningFlow](https://learn.microsoft.com/graph/api/resources/industrydata-provisioningflow?view=graph-rest-1.0)
- [securityGroupProvisioningFlow](https://learn.microsoft.com/graph/api/resources/industrydata-securitygroupprovisioningflow?view=graph-rest-1.0)
- [userProvisioningFlow](https://learn.microsoft.com/graph/api/resources/industrydata-userprovisioningflow?view=graph-rest-1.0)
