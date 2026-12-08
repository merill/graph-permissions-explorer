# DeviceManagementCloudCA.Read.All

> Allows the app to read certification authority information on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/DeviceManagementCloudCA.Read.All.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: Read Microsoft Cloud PKI objects
- Description: Allows the app to read certification authority information without a signed-in user.
- ID: 315b6e8c-d92a-4691-919d-00ce76d1344a
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Microsoft Cloud PKI objects
- Description: Allows the app to read certification authority information on behalf of the signed-in user.
- ID: ac5c8443-d999-471f-9247-ce92cf5c5560
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/deviceManagement/cloudCertificationAuthority` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/cloudCertificationAuthority/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/cloudCertificationAuthority/{id}/cloudCertificationAuthorityLeafCertificate` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/deviceManagement/reports/retrieveCloudPkiLeafCertificateReport` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementReportCloudPkiLeafCertificateReport |
| POST | `/deviceManagement/reports/retrieveCloudPkiLeafCertificateSummaryReport` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementReportCloudPkiLeafCertificateSummaryReport |

## Data it exposes

- [cloudCertificationAuthority](https://learn.microsoft.com/graph/api/resources/intune-cloudpkigraphservice-cloudcertificationauthority?view=graph-rest-1.0)
