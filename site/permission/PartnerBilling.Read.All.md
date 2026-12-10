# PartnerBilling.Read.All

> Allows the app to read all of billing data from Microsoft for your company's tenant, on behalf of the signed-in user. This includes reading billed and unbilled Usage and Invoice reconciliation data.

Source: https://graphpermissions.merill.net/permission/PartnerBilling.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all billing data for your company's tenant
- Description: Allows the app to read all of billing data from Microsoft for your company's tenant, without a signed-in user. This includes reading billed and unbilled azure usage and invoice reconciliation data.
- ID: 7c3e1994-38ff-4412-a99b-9369f6bb7706
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

### Delegated

- Display name: Read all billing data for your company's tenant
- Description: Allows the app to read all of billing data from Microsoft for your company's tenant, on behalf of the signed-in user. This includes reading billed and unbilled Usage and Invoice reconciliation data.
- ID: 8804798e-5934-4e30-8ce3-ef88257cecd4
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/reports/partners/billing/aggregatedUsage/billed/export` | v1.0, beta | Application, Delegated | Application, Delegated |  | Export-MgBetaReportPartnerBillingAggregatedUsageBilled |
| GET | `/reports/partners/billing/manifests/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportPartnerBillingManifest, Get-MgBetaReportPartnerBillingManifest |
| GET | `/reports/partners/billing/operations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  | Get-MgReportPartnerBillingOperation, Get-MgBetaReportPartnerBillingOperation |
| POST | `/reports/partners/billing/reconciliation/billed/export` | v1.0, beta | Application, Delegated | Application, Delegated |  | Export-MgReportPartnerBillingReconciliationBilled, Export-MgBetaReportPartnerBillingReconciliationBilled |
| POST | `/reports/partners/billing/reconciliation/unbilled/export` | v1.0, beta | Application, Delegated | Application, Delegated |  | Export-MgReportPartnerBillingReconciliationUnbilled, Export-MgBetaReportPartnerBillingReconciliationUnbilled |
| POST | `/reports/partners/billing/usage/billed/export` | v1.0, beta | Application, Delegated | Application, Delegated |  | Export-MgReportPartnerBillingUsageBilled, Export-MgBetaReportPartnerBillingUsageBilled |
| POST | `/reports/partners/billing/usage/unbilled/export` | v1.0, beta | Application, Delegated | Application, Delegated |  | Export-MgReportPartnerBillingUsageUnbilled, Export-MgBetaReportPartnerBillingUsageUnbilled |

## Data it exposes

- [partners-billing-attributeset](https://learn.microsoft.com/graph/api/resources/partners-billing-attributeset?view=graph-rest-1.0)
- [billedAggregatedUsage](https://learn.microsoft.com/graph/api/resources/partners-billing-billedaggregatedusage?view=graph-rest-1.0)
- [exportSuccessOperation](https://learn.microsoft.com/graph/api/resources/partners-billing-exportsuccessoperation?view=graph-rest-1.0)
- [failedOperation](https://learn.microsoft.com/graph/api/resources/partners-billing-failedoperation?view=graph-rest-1.0)
- [manifest](https://learn.microsoft.com/graph/api/resources/partners-billing-manifest?view=graph-rest-1.0)
- [operation](https://learn.microsoft.com/graph/api/resources/partners-billing-operation?view=graph-rest-1.0)
- [runningOperation](https://learn.microsoft.com/graph/api/resources/partners-billing-runningoperation?view=graph-rest-1.0)
- [unbilledUsage](https://learn.microsoft.com/graph/api/resources/partners-billing-unbilledusage?view=graph-rest-1.0)
