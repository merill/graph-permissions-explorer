# DeviceManagementCloudCA.ReadWrite.All

> Allows the app to read and write certification authority information on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/DeviceManagementCloudCA.ReadWrite.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read and write Microsoft Cloud PKI objects
- Description: Allows the app to read and write certification authority information without a signed-in user.
- ID: f15eb2ba-ef8a-4f70-991d-da5d045154e2
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write Microsoft Cloud PKI objects
- Description: Allows the app to read and write certification authority information on behalf of the signed-in user.
- ID: 93028c58-65aa-48db-a706-1fe4ada325ec
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (14)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/deviceManagement/cloudCertificationAuthority` | beta | Application, Delegated |  | DeviceManagementCloudCA.Read.All (Application) |  |
| POST | `/deviceManagement/cloudCertificationAuthority` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/cloudCertificationAuthority({id})` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/cloudCertificationAuthority({id})/changeCloudCertificationAuthorityStatus` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/cloudCertificationAuthority({id})/cloudCertificationAuthorityLeafCertificate` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/cloudCertificationAuthority({id})/revokeCloudCertificationAuthorityCertificate` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/cloudCertificationAuthority({id})/revokeLeafCertificate` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/cloudCertificationAuthority({id})/uploadExternallySignedCertificationAuthorityCertificate` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/cloudCertificationAuthority/{id}` | beta | Application, Delegated |  | DeviceManagementCloudCA.Read.All (Application) |  |
| PATCH | `/deviceManagement/cloudCertificationAuthority/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/deviceManagement/cloudCertificationAuthority/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/cloudCertificationAuthority/{id}/cloudCertificationAuthorityLeafCertificate` | beta | Application, Delegated |  | DeviceManagementCloudCA.Read.All (Application) |  |
| POST | `/deviceManagement/reports/retrieveCloudPkiLeafCertificateReport` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementReportCloudPkiLeafCertificateReport |
| POST | `/deviceManagement/reports/retrieveCloudPkiLeafCertificateSummaryReport` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementReportCloudPkiLeafCertificateSummaryReport |

## Data it exposes

- [cloudCertificationAuthority](https://learn.microsoft.com/graph/api/resources/intune-cloudpkigraphservice-cloudcertificationauthority?view=graph-rest-1.0)
